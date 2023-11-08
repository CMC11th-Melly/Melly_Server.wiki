## ⚙️ Melly의 캐시 관리 방법 

### ✅ Overview
인덱스 적용과 쿼리 최적화를 통해 서비스의 성능을 대폭 개선할 수 있습니다. 그중에는 유저들이 자주 조회하지만 데이터의 변화는 거의 없는 데이터들도 다수 포함되어 있습니다. 특히, Melly 서비스는 SNS 기반으로 쓰기 작업에 비해 **읽기 작업이 월등히 많으므로** 캐시를 적용함으로써 얻을 수 있는 성능 개선이 확실하다고 판단했습니다.

<br>

### ✅ Local Cache vs Distributed Cache
어플리케이션에서 캐시를 구현할 수 있는 방법에는 크게 **로컬 캐시**와 **글로벌 캐시**가 있습니다.

- 로컬 캐시는 서버의 메모리에 데이터를 적재함으로 **낮은 레이턴시**를 가지고, 별도의 **직렬화/역직렬화** 과정이 필요하지 않습니다. 하지만 **서버가 분산된 환경**에서는 각 **서버간 데이터 일관성 문제**가 발생할 수 있습니다.
- 글로벌 캐시는 Scale-out된 서버들간의 **데이터 일관성을 보장**할 수 있습니다. 하지만 Redis나 MemCached 같은 외부 솔루션과의 **네트워크 I/O 비용이 발생**하고 **직렬화/역직렬화** 과정이 필요합니다. 또한 중앙화된 글로벌 캐시 서버 한대만 사용한다면 **SPOF가 될 위험**이 있습니다.

서비스가 일정 규모로 커지면 적어도 2대 이상의 WAS 서버를 사용하게 될 것이고, 이때 캐시 데이터의 일관성을 보장해야 하므로 Melly 서비스에는 **분산 캐시**를 적용하기로 결정했고, 캐시 솔루션으로는 **Redis**를 선택했습니다.

<br>

### ✅ Management
Redis는 redis.conf라는 설정 파일을 통해 **메모리 관리**, **백업** 등을 설정할 수 있습니다. 현재 Melly의 Redis에 설정된 주요 설정입니다.

- max-memory : 700MB **(default: 0)**
- maxmemory-policy : allkeys-lru **(default: noeviction)**

**max-memory를 700MB로 설정한 근거**

현재 Redis가 설치된 EC2 서버의 스펙은 t2.micro이고 **1GB의 RAM**을 사용하고 있습니다. EC2에서 메모리가 부족할 경우 디스크 스왑이 발생하고, 한번 스왑된 페이지는 **계속 디스크 스왑이 발생**한다는 특징이 있습니다. Redis는 인메모리 DB이기에 **디스크에 비해 I/O 성능이 좋다**는 장점이 있지만, 스왑이 되는 순간 장점이 사라집니다. 현재 사용하고 있는 Redis는 **64bit 체제**이고 RAM 모두 사용 시 디스크 스왑이 발생합니다. 따라서 **EC2의 가용 메모리를 넘어서** Redis가 스왑되는 것을 막기 위해 maxmemory를 설정했습니다. Redis 관련 세미나를 통해 서버 가용 메모리의 60~70%로 maxmemory를 설정하는 것이 안정적이라는 걸 학습했고, 1GB의 70%인 **700MB**로 설정하게 되었습니다.
- [참고 세미나(강대명님의 우아한 레디스)](https://www.youtube.com/watch?v=mPB2CZiAkKM) 

**maxmemory-policy를 allkeys-lru로 설정한 이유**

레디스 공식 문서에서는 캐시의 일부 요소가 나머지 요소보다 훨씬 자주 액세스 될 것이라 예상될때 **allkeys-lru** 정책을 사용하도록 권장합니다. 실제 Melly 서비스 예시로 “작성된 메모리 상세 보기” 기능은 최신에 작성된 메모리가 유저들에 의해 자주 조회될 확률이 높습니다. 따라서 **allkeys-lru 정책을 선택하는것이 합리적**이라 판단할 수 있습니다. allkeys-lru와 같은 LRU 정책인 **volatile-lru**의 경우, 하나의 Redis 인스턴스에 **Cache와 Persistence가 함께 운영**될때 효과적입니다. 현재 Melly 서비스는 **Persistence 없이 cache와 토큰 저장소로만 활용**이 되기에 volatile-lru는 적합하지 않다고 판단했습니다. 
- [참고 공식문서 페이지](https://redis.io/docs/reference/eviction/)

<br>

### ✅ 캐시 적용 사례

Melly 서비스 내에 캐시를 적용한 부분이 많지만, 대표적인 케이스로 **스크랩한 장소의 개수를 카운트 하는 기능**을 가져왔습니다.

![캐시](https://github.com/CMC11th-Melly/Melly_Server/assets/82302520/09136c54-04c5-4b9b-bd1a-6797991e42f3)


### 기능명

- 마이페이지에서 스크랩 타입별로 장소 개수를 조회하는 기능

### 사용된 쿼리

```sql
SELECT tps.scrap_type , count(tps.id)
FROM tb_place_scrap tps
WHERE tps.user_id = 30
GROUP BY tps.scrap_type;
```

### 사용된 인덱스

- user_id_scrap_type_index **(user_id, scrap_type)**

### 캐시 적용 근거

- 사용자 패턴을 생각했을때 장소를 스크랩해서 캐시 Eviction이 일어나는 경우가 자주 일어나지 않을 것이라 판단함
- **다른 사용자의 행위로 인해** 캐시가 Eviction되는 경우는 없기에 캐시를 적용하기에 적합하다고 판단함

### 테스트 환경

**인프라 스펙**

> - 서버 : EC2 t2.micro (1CPU, 1RAM)
> - DB : EC2 t2.micro, MySQL
> - 토큰 저장소 : EC2 t2.micro, Redis
> - DB 저장 유저 수 : 10만
> - DB 저장 스크랩 수 : 100만
> - MySQL Max-Connection : 150 (Default)
> - Hikari 커넥션 풀
>     - MaxPoolSize : 10 (Default)
>     - Minimum-Idle-Size : 10 (Default)
> - Nginx Max-Connection : 60s (Default)

**테스트 시나리오**

- 동시 접속자 : 1초동안 500명
- 반복 횟수 : 2번

### 성능 개선 전 결과

- 성능 개선 없이 스크랩 조회 성능 테스트를 진행했을때의 TPS
<img width="1107" alt="스크린샷 2023-08-04 오후 10 56 12" src="https://github.com/CMC11th-Melly/Melly_Server/assets/82302520/eba8ab82-8f62-4682-8268-67e3aae8342f">
<img width="1125" alt="스크린샷 2023-08-04 오후 10 56 24" src="https://github.com/CMC11th-Melly/Melly_Server/assets/82302520/c9bd01d8-0818-4e6c-87ec-81242067b83a">

EC2 t2.micro 인스턴스의 **저사양 한계**로 커버링 인덱스를 적용했음에도 **14 TPS** 정도의 성능이 나오는걸 알 수 있습니다. 현재 상황에서 최대한 성능을 이끌어내기 위해서는 DB 접근을 최소화해서 **디스크 I/O를 최소화**해야 합니다. 따라서 해당 로직에 **캐시을 적용**해야 한다고 판단했습니다.

**프로젝트에 Redis 기반 캐시 적용**

```java
@Cacheable(value = "scrap-count:user-id", key = "#userId")
@Transactional(readOnly = true)
public List<PlaceScrapCountResponseDto> countByPlaceScrapType(Long userId) {

   User user = authenticatedUserChecker.checkAuthenticatedUserExist(userId);
   return placeScrapQueryRepository.getScrapedPlaceGrouping(user.getId());
}
```

### 성능 개선 효과

**성능 개선 후 스크랩 조회 성능 테스트를 진행했을때의 TPS**
<img width="1102" alt="스크린샷 2023-08-04 오후 11 04 47" src="https://github.com/CMC11th-Melly/Melly_Server/assets/82302520/2601a07b-86a2-4d2a-b96a-1eaa26d1598b">

<img width="1127" alt="스크린샷 2023-08-04 오후 11 05 00" src="https://github.com/CMC11th-Melly/Melly_Server/assets/82302520/8986d1c5-c232-4fd9-bf33-278dd561dbb1">

캐시 적용 후, **98 TPS**까지 성능이 향상된 것을 알 수 

있습니다. 캐시 적용 전과 비교해서 **약 7배의 조회 성능 개선**을 이뤄냈습니다.