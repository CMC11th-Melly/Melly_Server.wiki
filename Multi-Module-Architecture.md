## ✅ 멀티 모듈 구조 개념도

<p align="center">
<img width="633" alt="스크린샷 2023-11-07 오후 7 37 00" src="https://github.com/CMC11th-Melly/Melly_Server/assets/82302520/3b509f07-e7f4-4553-b81b-9a38638490af">
</p>


## ✅ 멀티 모듈 디렉토리 구조
프로젝트를 구성하는 각각의 기능들을 멀티 모듈 기반으로 분리함으로써 같은 기능에 포함되는 **라이브러리 의존성간의 응집성**을 높이고 **모듈별로 독립적인 확장**을 해나갈 수 있습니다. 모듈별 의존성을 Gradle의 **Implementation**으로 주입하면 Compile 타임에 모듈을 사용하는 컨슈머 모듈에 의존성이 침범되는걸 방지할 수 있습니다.
```bash
├── client:client-auth            # OAuth 리소스 서버와 통신하는 Client 모듈 (현재 OpenFeign 의존성 사용)
├── core:core-api                 # 모바일 클라이언트와 통신하는 API 모듈    
├── storage:db-core               # MySQL 기반의 저장소 모듈
├── storage:db-redis              # Redis 기반의 인메모리 저장소 모듈
├── infra:file                    # 파일 저장소 모듈 (현재 S3 의존성 사용)     
├── infra:mail                    # 메일 서비스 모듈 (현재 Java Mail 의존성 사용)
├── infra:notification            # 알림 서비스 모듈 (현재 FCM 의존성 사용) 
└── support:logging               # 로깅 모듈          
```