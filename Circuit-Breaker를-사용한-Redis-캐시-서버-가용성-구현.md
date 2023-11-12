## ⚙️ Circuit Breaker를 사용한 Redis 캐시 서버 가용성 구현

### ✅ Overview
서비스는 내부적인 문제가 발생해도 사용자에게 안정적인 응답 제공을 통한 가용성을 보장해야 합니다. Spring Cache와 Lettuce Client 기반 캐싱을 보완하는 과정에서 발견한 문제를 Resilence4j 라이브러리를 통한 서킷 브레이커 구현을 통해 해결하고자 합니다.

### ✅ Problem
Cache를 사용하기 위해서 다양한 전략이 존재합니다. 그중 Spring Cache의 @Cacheable은 Cache Aside 전략을 사용합니다. Cache Aside 전략을 사용하면 클라이언트는 우선 Redis에 캐시가 존재하는지 확인 후 캐시 값이 존재하지 않거나 Redis 캐시 서버에 문제가 있을 시 DB에서 데이터를 조회합니다.
<img width="657" alt="스크린샷 2023-11-12 오후 6 25 35" src="https://github.com/CMC11th-Melly/Melly_Server/assets/82302520/75fd551c-8cc5-4092-8fcd-21051415bacb">
