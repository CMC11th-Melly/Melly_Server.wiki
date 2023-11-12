## ⚙️ 토큰 저장용 Redis와 캐시용 Redis 분리를 통한 가용성 확보

### ✅ Overview
기존 프로젝트에서는 Token 저장소와 Cache를 하나의 Redis 서버에서 함께 사용했습니다. 해당 구성은 Token과 Cache가 서로에게 영향을 주는 구조입니다. Cache를 사용하는 API는 전체 서비스에서 일부이기 때문에 Cache 기능이 동작하지 않더라도 Token 저장소는 영향을 받지 않아야 합니다. 따라서 두 저장소를 분리하는 작업을 진행했습니다. 

<img width="407" alt="스크린샷 2023-11-13 오전 2 23 28" src="https://github.com/CMC11th-Melly/Melly_Server/assets/82302520/3268018e-697f-4191-a6a5-a1533f124ffb">

### ✅ Implementation

Token 저장소용 Redis 서버와 Cache용 Redis 서버를 별도의 Config 파일에 설정했습니다.

코드 링크 : [CacheConfig.java](https://github.com/CMC11th-Melly/Melly_Server/blob/develop/core/core-api/src/main/java/cmc/mellyserver/config/cache/CacheConfig.java)

```java
@EnableCaching
@Configuration
@Slf4j
public class CacheConfig {

   @Value("${spring.redis.cache.host}")
   private String host;
 
   @Value("${spring.redis.cache.port}")
   private int port;

   private static final String CACHE_CURCUIT_BREAKER = "cache_curcuit_breaker";

   @Bean(name = "redisCacheConnectionFactory")
   RedisConnectionFactory redisCacheConnectionFactory() {
	RedisStandaloneConfiguration redisStandaloneConfiguration = new RedisStandaloneConfiguration();
	redisStandaloneConfiguration.setHostName(host);
	redisStandaloneConfiguration.setPort(port);
	LettuceClientConfiguration lettuceClientConfiguration = LettuceClientConfiguration.builder()
		.commandTimeout(Duration.ofSeconds(1))
		.build();

	return new LettuceConnectionFactory(redisStandaloneConfiguration, lettuceClientConfiguration);
   }
}
```

코드 링크 : [RedisConfig.java](https://github.com/CMC11th-Melly/Melly_Server/blob/develop/storage/db-redis/src/main/java/cmc/mellyserver/dbredis/config/RedisConfig.java)
```java
@Configuration
public class RedisConfig {

   @Value("${spring.redis.token.host}") 
   private String host;

   @Value("${spring.redis.token.port}")
   private int port;

   /*
   Redis를 Cluster mode가 아닌 single node 모드로 사용하기에 RedisStandaloneConfiguration을 사용했습니다.
   Lettuce : Netty 기반의 비동기 클라이언트이므로 다른 Client보다 고성능입니다.
   */
   @Bean
   public RedisConnectionFactory redisConnectionFactory() {

	RedisStandaloneConfiguration redisStandaloneConfiguration = new RedisStandaloneConfiguration();
	redisStandaloneConfiguration.setHostName(host);
	redisStandaloneConfiguration.setPort(port);
	return new LettuceConnectionFactory(redisStandaloneConfiguration);
   }
}
```