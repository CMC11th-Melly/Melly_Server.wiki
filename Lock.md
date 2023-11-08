## ⚙️ Redis 기반 분산 락을 통한 동시성 문제 해결

### ✅ 서비스 내 동시성 문제 해결이 필요한 부분

<img width="234" alt="스크린샷 2023-11-08 오후 12 05 53" src="https://github.com/CMC11th-Melly/Melly_Server/assets/82302520/52070c01-f06d-4e76-9ebd-535e85a775b4">


### 기능명

- 카카오톡 초대장 링크를 통해 그룹에 참여하는 기능

### 제한 사항

- 하나의 그룹에는 **최대 10명**이 참여할 수 있다.

### 제한 위반시 에러

<img width="366" alt="스크린샷 2023-08-05 오후 9 24 11" src="https://github.com/CMC11th-Melly/Melly_Server/assets/82302520/d531334e-35b3-4545-a56a-809864ba5d7a">

<br>

Melly 서비스는 소규모 그룹의 추억 공유를 선호하고, 차후 그룹 인원 제한 확장을 서비스의 BM으로 만들수도 있겠다 생각하여 그룹 인원 10명 제한을 걸어놨습니다. 보통의 상황에서는 이 제약사항이 지켜지겠지만, 운이 좋지 않게 2명의 사용자가 동시에 그룹에 참여한다면 인원이 11명이 될 수 있습니다.

### ✅ 문제가 발생하는 코드

```java
    @Transactional
    public void participateToGroup(final Long userId, final Long groupId) {

        User user = userRepository.getById(userId);
        UserGroup userGroup = groupRepository.getById(groupId);
        Integer particiatedUserCount = groupAndUserRepository.countUserParticipatedInGroup(groupId);

        if (particiatedUserCount > 9) { // 문제가 발생 가능한 조건문입니다
            throw new BusinessException(ErrorCode.PARTICIPATE_GROUP_NOT_POSSIBLE);
        }

        checkUserAlreadyParticipatedInGroup(user, userGroup);
        groupAndUserRepository.save(GroupAndUser.of(user, userGroup));
    }
```

위의 코드에서는 현재 그룹 내 포함된 인원이 몇명인지를 체크하는 조건문이 포함되어있습니다. 해당 부분에 유저가 동시에 접속한다면 2명 모두 조건문을 통과할 수 있습니다.

- 멀티 쓰레드를 통한 동시 그룹 참여 테스트

```java
@DisplayName("동시에 그룹에 참여하면 제한 인원인 10명을 초과할 수 있다.")
    @Test
    void 동시에_그룹에_참여하면_제한인원인_10명을_초과할수_있다() throws InterruptedException {

        // given
        UserGroup group = UserGroup.builder().groupName("테스트 그룹").groupType(GroupType.FRIEND).build();
        UserGroup 테스트_그룹 = groupRepository.save(group);

        for (int i = 0; i < 9; i++) {
            User 모카 = 모카().회원();
            groupService.participateToGroup(모카.getId(), 테스트_그룹.getId());
        }

        // when
        User 동시접속유저_1 = 모카().회원();
        User 동시접속유저_2 = 모카().회원();

        Thread thread1 = new Thread(
                () -> groupService.participateToGroup(동시접속유저_1.getId(), 테스트_그룹.getId()));
        Thread thread2 = new Thread(
                () -> groupService.participateToGroup(동시접속유저_2.getId(), 테스트_그룹.getId()));

        thread1.start();
        thread2.start();

        Thread.sleep(1000);

        // then
        Integer count = groupAndUserRepository.countUserParticipatedInGroup(테스트_그룹.getId());
        Assertions.assertThat(count).isEqualTo(11);
    }
```

위의 테스트 코드처럼 두 쓰레드가 동시에 그룹 참여 메서드를 호출하면 그룹 인원이 11명이 된 것을 확인할 수 있습니다. 위의 현상을 방지하기 위해 **Redis 기반의 분산락**을 도입하기로 결정했습니다.

### ✅ Redis 기반 분산락 도입 근거

동시성 문제 해결을 위한 방법으로는 **Java Synchronized 키워드**, **JPA 비관적 락 & 낙관적 락**, **MySQL 네임드 락**, **레디스 분산락**이 대표적으로 고려됩니다. 적절한 락 기법을 고르기 위해 **확장성**, **인프라 비용**, **성능**이 3가지 관점에서 비교해봤습니다.

- Java Synchronized : 애플리케이션 레벨에서 가장 쉽게 적용할 수 있는 방법이지만, 하나의 서버 인스턴스에 대해서만 유효하기에 서버가 확장되면 동시성을 보장하지 못합니다.
- JPA 비관적 락 & 낙관적 락 : JPA 락은 **엔티티 자체의 변경 사항**에 대한 락을 거는 방식입니다. 현재 해결해야 하는 문제는 **조건문 로직에 대한 접근 제한**이기에 적절하지 못한 케이스 입니다.
- MySQL 네임드 락 : MySQL을 사용한다면 함께 사용할 수 있는 방식입니다. 하지만 MySQL에 트래픽이 몰리는 상황에서는 **락으로 인한 부하가 성능 저하**를 유발할 수 있습니다. 또한 **디스크 I/O가 발생**하기에 속도가 느린 편입니다.

다음은 락 메커니즘으로써 Redis를 선택할때의 장점입니다.

- Redis는 서버 인스턴스 외부에 존재하기에 서버가 확장되더라도 레디스를 통해 **일관된 동시성 제어**를 할 수 있기에 **확장성**이 있습니다.
- Redis는 기존 Melly 서비스에서 적극 사용중이기 때문에 **추가적인 인프라 비용이 발생하지 않습니다**.
- Redis는 **인메모리 DB**이기에 네트워크 I/O만 감안한다면 다른 분산락 기술에 비해 **높은 성능을 유지**합니다.

마지막으로 Redis는 락 메커니즘으로 **setnx 연산**과 **Redisson**이라는 자체 락 메커니즘을 제공해줍니다. 결론적으로 Melly 서비스는 **Redisson** 방식을 선택했습니다.

- Setnx는 **스핀락 기반 방식**으로, 락을 얻기 위한 쓰레드가 집중적으로 몰리면 **Redis에 과부화가 발생**합니다.
- Redisson은 **Pub/Sub 방식**을 사용하기에 락을 획득한 쓰레드가 락을 반환하면 그때 subscribe 하고 있던 쓰레드들이 락 획득을 시도함으로 **Redis에 부하가 적습니다**.

### ✅ AOP를 사용한 분산락 적용

분산락을 적용하기 위해서는 락을 획득하고 반납하는 보일러플레이트 코드가 들어가게 됩니다. 분산락을 차후 서비스가 성장하면서 재활용될 수 있는 부분이 생길것이라 판단되어 **AOP로 분리하는 작업**을 수행했습니다.

- 분산락 적용 AOP 분리 코드

```java
@Aspect
@Component
@RequiredArgsConstructor
@Slf4j
public class DistributedLockAop {

    private static final String REDISSON_LOCK_PREFIX = "LOCK:";

    private final RedissonClient redissonClient;

    @Around("@annotation(cmc.mellyserver.mellycore.common.aop.lock.annotation.DistributedLock)")
    public Object lock(final ProceedingJoinPoint joinPoint) throws Throwable {

        
        // 분산락을 적용하는 메서드의 시그니처를 가져옵니다.
        MethodSignature signature = (MethodSignature) joinPoint.getSignature();
        Method method = signature.getMethod();

        
        // 해당 메서드에 붙어있는 @DistributedLock 어노테이션의 메타 정보를 가져옵니다.
        DistributedLock distributedLock = method.getAnnotation(DistributedLock.class);

        
        // 메서드의 파라미터로 들어온 값을 파싱해서 락에 사용할 키를 만듭니다.
        String key = REDISSON_LOCK_PREFIX + CustomSpringELParser.getDynamicValue(signature.getParameterNames(),
																																	 joinPoint.getArgs(), distributedLock.key());

        // 분산락을 조회합니다.
        RLock rLock = redissonClient.getLock(key);

        try {
             
            // 분산락 획득을 시도합니다. 만약 기존에 락을 가지고 있는 쓰레드가 있다면 다른 쓰레드들은 대기합니다.
            boolean available = rLock.tryLock(distributedLock.waitTime(), distributedLock.leaseTime(), distributedLock.timeUnit());

            // 락 대기 타임아웃이 끝날때까지 락을 얻지 못하면 예외를 반환합니다.
            if (!available) { 
                throw new IllegalArgumentException("락 획득 실패로 로직 실행에 실패했습니다");
            }

            // 분산락 기능은 AOP 기반으로, 락 획득 시 본 메서드의 로직을 실행합니다.
            return joinPoint.proceed();

        } catch (InterruptedException e) {
            throw new InterruptedException();

        } finally {

            try {

                // 락을 다 사용했다면 락을 해제합니다.
                rLock.unlock();

            } catch (IllegalMonitorStateException e) {

                log.error("Redisson Lock이 이미 해제됐습니다. {} {}", method.getName(), key);
            }
        }
    }
}
```

- 실제 비즈니스 로직에 적용한 코드

```java
    @DistributedLock(key = "#groupId", waitTime = 3L, leaseTime = 2L) // 어노테이션을 등록하면 자동으로 분산락이 메서드에 적용됩니다
    @Transactional
    public void participateToGroup(final Long userId, final Long groupId) {

        User user = userRepository.getById(userId);
        UserGroup userGroup = groupRepository.getById(groupId);
        Integer particiatedUserCount = groupAndUserRepository.countUserParticipatedInGroup(groupId);

        if (particiatedUserCount > 9) {
            throw new BusinessException(ErrorCode.PARTICIPATE_GROUP_NOT_POSSIBLE);
        }

        checkUserAlreadyParticipatedInGroup(user, userGroup);
        groupAndUserRepository.save(GroupAndUser.of(user, userGroup));
    }
```

### ✅ 성능 개선 효과

실제 똑같은 멀티 쓰레드 환경에서 테스트를 진행했을때 10명 제한이 지켜지는걸 확인할 수 있었습니다.