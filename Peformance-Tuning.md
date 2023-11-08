## ⚙️ 대규모 트래픽 상황을 가정한 로그인 성능 개선

### ✅ Overview

서비스 내에서 **선착순 이벤트**를 진행하거나 애초에 **가입 유저가 많으면서 DAU가 높은 서비스**라면 일시적으로 로그인 기능에 **동시접속자가 몰리는 상황**을 대비해야 합니다. 현재 인프라 스펙에서 어느 정도의 동시접속자를 수용할 수 있고 TPS는 얼마 정도 나오는지 테스트를 진행했습니다.

### ✅ 테스트 환경

**인프라 스펙**

> - 서버 : EC2 t2.micro (1CPU, 1RAM)
> - DB : EC2 t2.micro, MySQL
> - 토큰 저장소 : EC2 t2.micro, Redis
> - DB 저장 유저 수 : 10만
> - MySQL Max-Connection : 150 (Default)
> - Hikari 커넥션 풀
>     - MaxPoolSize : 10 (Default)
>     - Minimum-Idle-Size : 10 (Default)
> - Nginx Max-Connection : 60s (Default)

**테스트 시나리오**

> - 동시 접속자 : 1초동안 500명
> - 반복 횟수 : 2번

### ✅ 성능 개선 전 결과

- 성능 개선 없이 로그인 성능 테스트를 진행했을때의 TPS

![스크린샷 2023-08-04 오후 4.20.59.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d8be7b21-4f9a-4bf7-b8a4-7d75de8d84f6/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-08-04_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_4.20.59.png)

![스크린샷 2023-08-04 오후 4.21.24.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d0a54866-ad04-47eb-a88c-f29c1b2624ea/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-08-04_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_4.21.24.png)

TPS 그래프를 보면 **8 TPS** 정도의 처리량으로 로그인을 처리하다가 **Nginx의 timeout 시간인 60초**부터 **504 Error**가 발생하면서 로그인이 실패하는걸 알 수 있습니다. 

**EC2 t2.micro**라는 낮은 스펙의 인스턴스 내에서 최대한의 성능 개선을 이뤄보기 위해 **에러 발생률 감소**와 **TPS 수치 개선**을 목적으로 성능 최적화를 진행했습니다.

### 성능 개선 방향 및 결과

성능 개선을 위해 코드 단에서 병목 지점이 될 수 있는 코드를 분석했습니다. 

- 성능 개선 전 로그인 로직

```java
@Transactional
    public TokenResponseDto login(AuthLoginRequestDto authLoginRequestDto) {

        User user = checkEmail(authLoginRequestDto.getEmail()); // ----- 1
        checkPassword(authLoginRequestDto.getPassword(), user.getPassword()); // ----- 2

        user.updateLastLoginTime(LocalDateTime.now());

        String accessToken = tokenProvider.createAccessToken(user.getId(), user.getRoleType());
        RefreshTokenDto refreshToken = tokenProvider.createRefreshToken(user.getId(), user.getRoleType());

        // ----- 3
        refreshTokenRepository.save(new RefreshToken(refreshToken.getToken(), user.getId()), refreshToken.getExpiredAt());

        // ----- 4
        fcmService.saveToken(user.getId(), authLoginRequestDto.getFcmToken());

        return TokenResponseDto.of(accessToken, refreshToken.getToken());
    }
```

1. DB에 이메일이 존재하는지 체크하는 부분입니다. **디스크 랜덤 I/O**가 발생합니다.
2. DB에 암호화해서 저장한 비밀번호와 입력한 비밀번호가 일치하는지 확인합니다. 복호화를 위한 **CPU 연산 시간이 증가**합니다.
3. 리프레시 토큰을 Redis에 저장하는 부분입니다. 외부 EC2에 Redis를 구축해서 **네트워크 I/O**가 발생합니다.
4. 사용자의 FCM 토큰을 Redis에 저장하는 부분입니다. 외부 EC2에 Redis를 구축해서 **네트워크 I/O**가 발생합니다.

현재 코드 상에서의 병목 지점을 크게 3가지로 분류했습니다.

- DB에 **Index가 설정되어 있지 않아** 데이터 조회 시간 증가
- 비밀번호 **암호화 강도**가 EC2 CPU 스펙에 비해 너무 강력함
- 네트워크 I/O가 발생하는 부분을 **동기적으로 처리**해서 쓰레드가 지연됨

해당 문제를 해결하기 위해 조치한 사항입니다.

- Email 컬럼에 대한 **인덱스 생성**
- Spring Security PasswordEncoder의 **Strength(암호화 강도)를 20에서 4로 감소**
- Redis에 FCM 토큰을 저장하는 로직을 **비동기 이벤트 기반**으로 변경

- 성능 개선 후 테스트를 진행했을때 TPS

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a8e3cfdc-d79f-4a8b-9e9a-876d2c870e24/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/85ce6828-3039-4483-83e7-0649e380909f/Untitled.png)

성능 개선 전과 동일한 세팅으로 테스트를 진행했을때, **에러율 0%**와 **58 TPS**를 달성한 것을 알 수 있습니다. 즉, 성능 개선 작업을 통해 **TPS를 7배 상승** 시키는 결과를 얻었습니다. 

DB에 적재된 **유저의 수가 더 증가**하고 **동시접속자의 수가 훨씬 증가**한다면,

- 서버 인스턴스의 **스케일 아웃, 스케일 업**
- 서버 인스턴스 스케일 업에 따른 Hikari 커넥션 풀 **적정 사이즈 변경**
- Nginx의 Keep-Alive 설정 튜닝
- **Rate Limiter**를 통한 동시 접속자 제한
- **큐 서비스** (AWS SQS)를 사용한 동시 접속 속도 제한

위의 방법들을 고려해 볼 수 있다고 생각됩니다.