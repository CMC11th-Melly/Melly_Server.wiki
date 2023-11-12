## ⚙️ Circuit Breaker를 사용한 Redis 캐시 서버 가용성 구현

### ✅ Overview
서비스는 내부적인 문제가 발생해도 사용자에게 안정적인 응답 제공을 통한 가용성을 보장해야 합니다. Spring Cache와 Lettuce Client 기반 캐싱을 보완하는 과정에서 발견한 문제를 Resilence4j 라이브러리를 통한 서킷 브레이커 구현을 통해 해결하고자 합니다.

### ✅ Problem
Cache를 사용하기 위해서 다양한 전략이 존재합니다. 그중 Spring Cache의 @Cacheable은 Cache Aside 전략을 사용합니다. Cache Aside 전략을 사용하면 클라이언트는 우선 Redis에 캐시가 존재하는지 확인 후 캐시 값이 존재하지 않거나 Redis 캐시 서버에 문제가 있을 시 DB에서 데이터를 조회합니다.

<img width="657" alt="스크린샷 2023-11-12 오후 6 25 35" src="https://github.com/CMC11th-Melly/Melly_Server/assets/82302520/75fd551c-8cc5-4092-8fcd-21051415bacb">

이러한 배경 지식을 기반으로 현재 프로젝트 상에서 임의로 Redis 서버를 종료했습니다. 저의 가정대로라면 Redis 서버에 문제가 발생했기에 직접 DB에서 조회하는 로직을 실행해야했습니다. 하지만 실제 @Cacheable을 사용하여 캐시 호출 시 무한 로딩 발생 후 시스템에 장애가 발생했습니다. Lettuce 클라이언트는 Connection을 재생성하기 위해 주기적으로 Redis 서버로 접속 요청을 보냈습니다. 

<img width="681" alt="스크린샷 2023-11-12 오후 6 40 18" src="https://github.com/CMC11th-Melly/Melly_Server/assets/82302520/e6a1c076-ecc0-48b3-bf75-972fd1ed4d83">

즉, Redis 서버 장애 시 DB 쿼리로 우회하는 방식은 사용자가 직접 구현해줘야 한다고 생각했습니다. 예외 발생 시 Fallback 메서드를 호출하는 방식을 떠올렸고, Resilence4j의 Circuit Breaker를 적용해보기로 했습니다.
