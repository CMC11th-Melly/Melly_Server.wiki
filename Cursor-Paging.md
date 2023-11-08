## ⚙️ Cursor 기반 페이징을 통한 조회 성능 최적화

### ✅ Overview

Melly 서비스는 **리스트를 조회**해야 하는 기능이 많고, 모바일 기반 서비스인 만큼 **무한 스크롤을 제공**해야 했습니다. 페이징을 하는 방법에는 크게 **Offset 기반 페이징**과 **Cursor**(No-Offset) **기반 페이징**이 있습니다. 

Offset 기반 페이징은 **구현이 간단하다**는 장점이 있고 주로 **웹서비스의 게시판**이나 **어드민 페이지**에서 많이 사용됩니다. 하지만 Offset 기반 페이징은 Offset + Limit 만큼의 데이터를 DB에서 조회한 후, Limit만큼의 데이터만 필터링 하는 방식으로 동작하기에 **데이터 규모가 커지고**, **뒤에 있는 데이터를 조회할수록** 조회 성능의 **비효율성**이 커집니다. 또한 데이터의 삽입 삭제가 잦다면 **페이징의 결과물이 누락**되거나 **중복되는 결과**나 나타날 위험도 있습니다.

반면 Cursor 기반 페이징은 MySQL의 **클러스터링 인덱스를 기반**으로 조건문을 통해 검색 범위를 줄이므로, 항상 **첫 페이지를 조회하는 성능**을 유지할 수 있습니다.

### ✅ **Cursor** 페이징 적용이 필요한 기능

<img width="250" alt="스크린샷 2023-08-04 오후 10 56 12" src="https://github.com/CMC11th-Melly/Melly_Server/assets/82302520/f96683db-8e69-451e-8715-2c98d898e7ce">

**기능명**

- 마이페이지에서 내가 작성한 메모리 목록을 가져오는 기능

**사용 인덱스**

- group_id_type_idx **(group_id, group_type)**

### 테스트 환경

**인프라 스펙**

> - 서버 : EC2 t2.micro (1CPU, 1RAM)
> - DB : EC2 t2.micro, MySQL
> - DB 저장 메모리 수 : 100만
> - MySQL Max-Connection : 150 (Default)
> - Hikari 커넥션 풀
>     - MaxPoolSize : 10 (Default)
>     - Minimum-Idle-Size : 10 (Default)

**테스트 시나리오**

> - 동시 접속자 : 1초동안 500명
> - 반복 횟수 : 5번
> - 반복 횟수 5번 선정 이유 : 페이징 쿼리는 한 페이지만 조회하기 보다 **스크롤과 함께 연속적인 페이지를 조회**하는 경우가 많기에, 이전 테스트들과 다르게 반복횟수를 5번으로 증가시켰습니다.

### ✅ **Cursor** 기반 페이징 적용

No-Offset 기반 페이징을 적용하기 위해 Where절에서 클러스터링 인덱스인 memory_id로 범위를 좁히는 쿼리를 작성했습니다. 성능이 바로 최적화 될 것이라 생각했지만 **JOIN이 추가**되면서 예상치 못한 성능 저하가 발생했습니다. 하단의 실행 계획을 봤을때 **Using Temporary**와 **Using Filesort**가 발생하며 쿼리 성능을 저하시키는걸 알 수 있습니다.

- No-Offset 적용 직후 쿼리

```sql
SELECT title, tug.group_type
FROM tb_memory
INNER JOIN tb_user_group tug on tb_memory.group_id = tug.group_id
WHERE memory_id < 989999 and tug.group_type = 'FRIEND'
ORDER BY memory_id DESC 
LIMIT 10
```

- No-Offset 적용 직후 실행 계획

<img width="800" alt="스크린샷 2023-08-04 오후 10 56 12" src="https://github.com/CMC11th-Melly/Melly_Server/assets/82302520/00457d6d-ad84-41c7-90f6-ea74625e476c">


- 페이징 쿼리를 실행했을때 소요 시간
<img width="800" alt="스크린샷 2023-08-04 오후 10 56 12" src="https://github.com/CMC11th-Melly/Melly_Server/assets/82302520/bb60ef22-bbac-488f-95d2-bd163e2a12e9">

해당 문제를 분석 결과 **정렬 기능을 쿼리에서 제외**하면 최적의 성능이 확보되는걸 확인했고, 한번에 조회하는 데이터가 10개라는 적은 숫자임을 고려하여 **어플리케이션 단에서 직접 정렬을 수행**하기로 결정했습니다.

### ✅ 최종 성능 개선 효과

- 성능 개선 적용 후 어플리케이션 코드

```java
 public Slice<MemoryResponseDto> searchMemoryUserCreatedForMyPage(Long lastId, 
																									      Pageable pageable, 
																									                Long userId, 
																										              GroupType groupType) {

    List<MemoryResponseDto> result = query.select(Projections.constructor(MemoryResponseDto.class,
                        memory.id,
                        memory.title,
                        memory.imagePath,
                        memory.visitedDate,
                        userGroup.groupType
                ))
                .from(memory)
                .innerJoin(userGroup).on(userGroup.id.eq(memory.groupId)).fetchJoin()
                .where(
                        isActive(),
                        ltMemoryId(lastId),
                        createdByLoginUser(userId),
                        eqGroup(groupType)
                )
                .limit(pageable.getPageSize() + 1)
                .fetch();

        // 어플리케이션에서 직접 정렬을 수행하는 코드
        List<MemoryResponseDto> reversedResult = result.stream()
                .sorted((dto1, dto2) -> Long.compare(dto2.getMemoryId(), dto1.getMemoryId()))
                .collect(Collectors.toList());
        
        // Slice 타입으로 변경하는 메서드
        return transferToSlice(pageable, reversedResult);
    }
```

- 쿼리에서 정렬 삭제 후 실행 계획
<img width="800" alt="스크린샷 2023-08-04 오후 10 56 12" src="https://github.com/CMC11th-Melly/Melly_Server/assets/82302520/ac231da0-68cc-4a62-9db7-80265bc95970">


Group 테이블의 경우 **인덱스 풀스캔**, Memory 테이블의 경우 **레인지 스캔**이 발생하는걸 알 수 있습니다. 또한 Group 테이블 조회 시 **Using Temporary**와 **Using Filesort**가 제거된 것을 알 수 있습니다.

- 쿼리에서 정렬 삭제 후 쿼리 시간

<img width="800" alt="스크린샷 2023-08-04 오후 10 56 12" src="https://github.com/CMC11th-Melly/Melly_Server/assets/82302520/b9efb93e-023f-45bb-9edd-cbde14e28380">


정렬 기능을 삭제한뒤 쿼리 시간이 확연히 단축된 것을 알 수 있습니다.

- 성능 개선 후 페이징 처리 TPS 수치 (커서 위치 : 20번)

<img width="800" alt="스크린샷 2023-08-04 오후 10 56 12" src="https://github.com/CMC11th-Melly/Melly_Server/assets/82302520/4b035894-a0c5-4128-a669-12348e7fd823">

<img width="800" alt="스크린샷 2023-08-04 오후 10 56 12" src="https://github.com/CMC11th-Melly/Melly_Server/assets/82302520/dedd008c-d62b-48b9-aa08-db047cec0d83">

- 성능 개선 후 페이징 처리 TPS 수치 (커서 위치 : 989999번)

<img width="800" alt="스크린샷 2023-08-04 오후 10 56 12" src="https://github.com/CMC11th-Melly/Melly_Server/assets/82302520/a174e1ce-ebcd-4fea-8383-3b5b5417a253">

<img width="800" alt="스크린샷 2023-08-04 오후 10 56 12" src="https://github.com/CMC11th-Melly/Melly_Server/assets/82302520/3fcb6cc7-4c1c-464a-a003-920160d32e71">

테스트 결과 데이터셋 처음과 마지막 모두에서 **130 TPS** 정도의 비슷한 성능을 이끌어낸 것을 알 수 있습니다. DB 쿼리에서 해결이 되지 않는다면 어플리케이션의 도움을 받는것도 좋은 방법이 될 수 있으므로 **다방면으로 해결방안을 찾아야 한다는걸** 느낄 수 있었습니다.