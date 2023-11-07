<details>
<summary>Redis 옵션 설정을 통한 효율적 사용</summary>
<div>

## Redis 옵션 설정

Redis는 **redis.conf**라는 설정 파일을 통해 **메모리 관리**, **백업** 등의 기능을 설정할 수 있습니다. 현재 Melly의 Redis에 설정된 **주요 옵션 리스트**입니다.

> **redis.conf 설정 옵션**
> 
> - maxmemory : 700MB (default: 0)
> - maxmemory-policy : allkeys-lru (default: noeviction)
> - max-clients: 50000 (default: 10000)

### max-memory를 700MB로 설정한 이유

현재 Redis가 설치된 EC2 서버의 스펙은 t2.micro이고 **1GB의 RAM**을 사용하고 있습니다. WAS가 설치된 EC2의 경우 디스크 스왑을 통해 부족한 메모리를 확보했지만, 한번 스왑된 페이지는 **계속 디스크 스왑이 발생**한다는 특징이 있습니다. Redis는 인메모리 DB이기에 **디스크에 비해 I/O 성능이 좋다**는 장점이 있지만, 스왑이 되는 순간 장점이 사라집니다. 현재 사용하고 있는 Redis는 **64bit 체제**이고 RAM 모두 사용 시 디스크 스왑이 발생합니다. 따라서 **EC2의 가용 메모리를 넘어서** Redis가 스왑되는 것을 막기 위해 maxmemory를 설정했습니다. 

Redis 관련 세미나를 통해 서버 가용 메모리의 60~70%로 maxmemory를 설정하는 것이 안정적이라는 걸 학습했고, 1GB의 70%인 **700MB**로 설정하게 되었습니다.
- [참고 세미나(강대명님의 우아한 레디스)](https://www.youtube.com/watch?v=mPB2CZiAkKM) 
### maxmemory-policy를 allkeys-lru로 설정한 이유

레디스 공식 문서에서는 캐시의 일부 요소가 나머지 요소보다 훨씬 자주 액세스 될 것이라 예상될때 **allkeys-lru** 정책을 사용하도록 권장합니다. 실제 Melly 서비스 예시로 “작성된 메모리 상세 보기” 기능은 최신에 작성된 메모리가 유저들에 의해 자주 조회될 확률이 높습니다. 따라서 **allkeys-lru 정책을 선택하는것이 합리적**이라 판단할 수 있습니다. allkeys-lru와 같은 LRU 정책인 **volatile-lru**의 경우, 하나의 Redis 인스턴스에 **Cache와 Persistence가 함께 운영**될때 효과적입니다. 현재 Melly 서비스는 **Persistence 없이 cache와 TTL을 설정한 토큰 저장소로만 활용**이 되기에 volatile-lru는 적합하지 않다고 판단했습니다. 

### max-client를 50000으로 설정한 이유

max-client만큼 레디스에 접근이 가능합니다. 현재는 **하나의 WAS 인스턴스만 Redis를 사용**하고 있고, WAS 서버의 스펙 상 max-client가 50000까지 올라갈 가능성은 희박하지만 차후 **스케일 업**을 통해 WAS 서버가 증가하고 Redis 커넥션이 증가할 경우를 대비해 50000으로 설정했습니다.

</div>
</details>




