## ⚙️ Circuit Breaker를 사용한 Redis 캐시 서버 가용성 구현

### ✅ Overview
서비스는 내부적인 문제가 발생해도 사용자에게 안정적인 응답 제공을 통한 가용성을 보장해야 합니다. Spring Cache와 Lettuce Client 기반 캐싱을 보완하는 과정에서 발견한 문제를 Resilence4j 라이브러리를 통한 서킷 브레이커 구현을 통해 해결하고자 합니다.

### ✅ Problem
Cache를 사용하기 위해서 다양한 전략이 존재합니다. 그중 Spring Cache의 @Cacheable은 **Cache Aside** 전략을 사용합니다. Cache Aside 전략을 사용하면 클라이언트는 우선 Redis에 캐시가 존재하는지 확인 후 캐시 값이 존재하지 않거나 Redis 캐시 서버에 문제가 있을 시 DB에서 데이터를 조회합니다.

<img width="657" alt="스크린샷 2023-11-12 오후 6 25 35" src="https://github.com/CMC11th-Melly/Melly_Server/assets/82302520/75fd551c-8cc5-4092-8fcd-21051415bacb">


이러한 배경 지식을 기반으로 현재 프로젝트 상에서 임의로 Redis 서버를 종료했습니다. 저의 가정대로라면 Redis 서버에 문제가 발생했기에 직접 DB에서 조회하는 로직을 실행해야했습니다. 하지만 실제 @Cacheable을 사용하여 캐시 호출 시 무한 로딩 발생 후 시스템에 장애가 발생했습니다. 따라서 Redis 서버 장애 시 DB 쿼리로 우회하는 방식은 사용자가 직접 구현해야 합니다. 예외 발생 시 Fallback 메서드를 호출하는 방식을 떠올렸고, `Resilence4j`의 `Circuit Breaker`를 적용해보기로 했습니다.


<img width="391" alt="스크린샷 2023-11-12 오후 7 19 48" src="https://github.com/CMC11th-Melly/Melly_Server/assets/82302520/11b2b549-988f-4154-8e9d-af9fffa06b69">

**서킷 브레이커**

서킷 브레이커의 핵심 목적은 `시스템 장애 전파 방지`와 `장애 시스템 회복 시간 확보`입니다.
- CLOSE : 장애 상황이 아니라 판단한 상태
- OPEN : 시스템에 장애가 있다고 판단 후, 해당 시스템을 격리하는 상태
- HALF_OPEN : OPEN 상태의 서킷을 CLOSE로 변경할지 OPEN으로 유지할지 판단하는 상태
### ✅ Implementation

기존 Spring Cache를 커스터마이징하기 위해서는 Cache와 CacheManager를 재정의해야 합니다.

코드 링크 : [CacheConfig.java](https://github.com/CMC11th-Melly/Melly_Server/blob/a9d65fe8192c9f8007cbe2e8316abdbf781e60cf/core/core-api/src/main/java/cmc/mellyserver/config/cache/CacheConfig.java)
```java
@Bean
public CacheManager redisCacheManager(@Qualifier("redisCacheConnectionFactory") RedisConnectionFactory connectionFactory) {

	RedisCacheConfiguration defaultConfig = RedisCacheConfiguration.defaultCacheConfig()
		.serializeValuesWith(RedisSerializationContext.SerializationPair.fromSerializer(
			new GenericJackson2JsonRedisSerializer(objectMapper())));

	Map<String, RedisCacheConfiguration> redisCacheConfigMap = new HashMap<>();
    
        .... // 생략

	RedisCacheManager redisCacheManager = RedisCacheManager.builder(connectionFactory)
		.withInitialCacheConfigurations(redisCacheConfigMap)
		.build();

	CircuitBreakerRegistry circuitBreakerRegistry = configCircuitBreaker(); // 서킷 브레이커 설정 정보 등록

        // 커스텀한 CacheManager를 등록. 이때 서킷 브레이커 인스턴스를 주입한다. 
        return new CustomCacheManager(redisCacheManager, circuitBreakerRegistry.circuitBreaker(CACHE_CURCUIT_BREAKER));
}
```
서킷 브레이커 설정을 자세히 살펴보겠습니다. Resilence4j 기반 Circuit Breaker의 가장 보편적인 사용법은 AOP 기반으로 @CircuitBreaker 어노테이션을 붙여서 사용하는 것입니다. 하지만, Cache 객체에는 AOP 기반으로 적용할 수 없기에 직접 Circuit Breaker 인스턴스를 생성 후 Cache에 주입하는 방식을 사용했습니다.

코드 링크 : [CacheConfig.java](https://github.com/CMC11th-Melly/Melly_Server/blob/a9d65fe8192c9f8007cbe2e8316abdbf781e60cf/core/core-api/src/main/java/cmc/mellyserver/config/cache/CacheConfig.java)
```java
private CircuitBreakerRegistry configCircuitBreaker() {

CircuitBreakerConfig config = CircuitBreakerConfig
	.custom()
	.slidingWindowType(CircuitBreakerConfig.SlidingWindowType.COUNT_BASED) // 개수 베이스로 서킷 Open 여부 판별
	.slidingWindowSize(5) // 슬라이딩 윈도우 크기
	.failureRateThreshold(80) // Open으로 판별되는 비율
	.waitDurationInOpenState(Duration.ofSeconds(20)) // Open 상태가 유지되는 시간
	.permittedNumberOfCallsInHalfOpenState(4) // Half Open 상태에서 몇개의 요청을 체크하는지 여부
	.automaticTransitionFromOpenToHalfOpenEnabled(true) // Open에서 Half Open 상태로 자동으로 변경 여부
	.recordExceptions(QueryTimeoutException.class) // 등록한 예외가 발생하면 서킷 브레이커 카운트 증가
	.build();

        CircuitBreakerRegistry circuitBreakerRegistry = CircuitBreakerRegistry.custom().withCircuitBreakerConfig(config)
		.addRegistryEventConsumer(new RegistryEventConsumer<CircuitBreaker>() {

		@Override
		public void onEntryAddedEvent(EntryAddedEvent<CircuitBreaker> entryAddedEvent) {

			CircuitBreaker.EventPublisher eventPublisher = entryAddedEvent.getAddedEntry().getEventPublisher();

			eventPublisher.onStateTransition(event -> log.info("onStateTransition {}", event)); // 서킷의 상태가 바뀔때 발생하는 이벤트
			eventPublisher.onError(event -> log.error("onError {}", event)); // 사용자가 등록한 예외를 감지
			eventPublisher.onSuccess(event -> log.info("onSuccess {}", event)); // 정상적으로 동작했을시 감지
			eventPublisher.onCallNotPermitted(event -> log.info("onCallNotPermitted {}", event)); // 서킷이 Open된 이후 들어온 요청 감지
		}

	}).build();
return circuitBreakerRegistry;
}
```
CustomCacheManager는 Cache로 서킷 브레이커 인스턴스를 전달해주는 역할을 합니다.

코드 링크 : [CustomCacheManager.java](https://github.com/CMC11th-Melly/Melly_Server/blob/a9d65fe8192c9f8007cbe2e8316abdbf781e60cf/core/core-api/src/main/java/cmc/mellyserver/config/cache/CustomCacheManager.java)
```java
@Slf4j
public class CustomCacheManager implements CacheManager {

	private final CacheManager delegate;

	private final CircuitBreaker circuitBreaker;

	public CustomCacheManager(CacheManager delegate, CircuitBreaker circuitBreaker) {
		this.delegate = delegate;
		this.circuitBreaker = circuitBreaker;
	}

	@Override
	public Cache getCache(String name) {

		return new CustomCache(delegate.getCache(name), circuitBreaker);
	}

	@Override
	public Collection<String> getCacheNames() {
		return delegate.getCacheNames();
	}
}
```
CustomCache에서는 서킷 브레이커를 사용하여 캐시를 조회합니다. 예외가 발생하면 Fallback 메서드를 실행합니다. Spring Cache는 ValueWrapper 값으로 null을 반환하면 캐시가 적용된 실제 로직을 실행해서 DB 조회를 합니다.

코드 링크 : [CustomCache.java](https://github.com/CMC11th-Melly/Melly_Server/blob/a9d65fe8192c9f8007cbe2e8316abdbf781e60cf/core/core-api/src/main/java/cmc/mellyserver/config/cache/CustomCache.java)
```java
@Slf4j
public class CustomCache implements Cache {

	private final Cache globalCache;

	private final CircuitBreaker circuitBreaker;

	public CustomCache(Cache globalCache, CircuitBreaker circuitBreaker) {
		this.globalCache = globalCache;
		this.circuitBreaker = circuitBreaker;

	}

	@Override
	public ValueWrapper get(Object key) {

		Supplier<ValueWrapper> flightsSupplier = () -> (globalCache.get(key)); // 실행할 로직. Redis 분산 캐시의 메서드를 호출.

		return Decorators
			.ofSupplier(flightsSupplier) // 실행할 로직을 등록
			.withCircuitBreaker(circuitBreaker) // 서킷 브레이커 인스턴스 등록
			.withFallback((e) -> fallback()) // 예외 발생시 실행할 Fallback 메서드 등록
			.decorate().get();

	}

	private ValueWrapper fallback() {
		log.error("global cache server down, fallback method start");
		return null; // null을 반환하면 spring cache가 cache miss로 판단 후 DB 조회 로직을 실행합니다.
	}
}
```

### ✅ Result

Redis 서버가 다운된 후, 캐시를 조회하는 로직을 호출하면 지정한 fallback 메서드가 실행되며 실제 DB에서 조회를 하게 됩니다.

```bash
onError : CircuitBreaker 'cache_curcuit_breaker' recorded an error: 'org.springframework.dao.QueryTimeoutException: Redis command timed out'. Elapsed time: 1006 ms

[cmc.mellyserver.config.cache.CustomCache.fallback:50] - global cache server down, fallback method start

[org.hibernate.engine.jdbc.spi.SqlStatementLogger.logStatement:133] - select u1_0.user_id,u1_0.age_group,u1_0.created_date,u1_0.email,u1_0.enable_app_push,u1_0.enable_comment_like_push,u1_0.enable_comment_push,u1_0.fcm_token,u1_0.gender,u1_0.last_modified_date,u1_0.nickname,u1_0.password,u1_0.profile_image,u1_0.provider,u1_0.role_type,u1_0.social_id,u1_0.user_status from tb_user u1_0 where u1_0.user_id=?
```

일정 횟수만큼 error가 발생하면 서킷이 OPEN 상태로 변경됩니다. 이때부터 Redis 조회를 시도하지 않고 Fail Fast로 바로 DB 조회를 진행합니다.
```bash
onError: CircuitBreaker 'cache_curcuit_breaker' recorded an error: 'org.springframework.dao.QueryTimeoutException: Redis command timed out'. Elapsed time: 1006 ms

onStateTransition : CircuitBreaker 'cache_curcuit_breaker' changed state from CLOSED to OPEN

```

Redis 서버 복구 후, HALF_OPEN 상태에서 Success Call을 일정 횟수 이상 실행하면 서킷의 상태가 CLOSED로 돌아옵니다.

```bash
onSuccess : CircuitBreaker 'cache_curcuit_breaker' recorded a successful call. Elapsed time: 3 ms

onSuccess : CircuitBreaker 'cache_curcuit_breaker' recorded a successful call. Elapsed time: 3 ms

onSuccess : CircuitBreaker 'cache_curcuit_breaker' recorded a successful call. Elapsed time: 3 ms

onSuccess : CircuitBreaker 'cache_curcuit_breaker' recorded a successful call. Elapsed time: 2 ms

onStateTransition : CircuitBreaker 'cache_curcuit_breaker' changed state from HALF_OPEN to CLOSED
```
이렇게 Spring Cache와 Resilence4j 서킷 브레이커 조합을 통해 가용성을 보장하는 캐시 기능을 구현해볼 수 있었습니다.

### ✅ 결론

서킷 브레이커를 사용하여 분산 캐시 서버가 회복될때까지 DB에서 데이터를 조회하도록 구현했습니다. Redis 서버를 싱글 인스턴스가 아닌 클러스터로 운영한다면 Failover 작업이 빠르게 진행될 것입니다. 하지만 죽은 노드가 교체되는 동안 유저 트래픽은 얼마든지 들어올 수 있기에 DB로 우회해서 조회하는 작업은 마지막 방안으로 꼭 구현해놔야 한다고 생각합니다. 

데이터 조회의 비중이 큰 대규모 서비스의 경우 대부분의 트래픽을 캐시 서버가 먼저 처리합니다. 캐시 서버의 장애로 트래픽이 일시적으로 DB에 집중된다면 DB에 장애가 전파될 수 있습니다. 따라서 DB 직접 조회 이외에도 다계층의 Cache Layer를 구현함으로써 DB로 향하는 트래픽을 최소화해야 합니다.