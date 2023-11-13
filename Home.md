<p align="center">
<img src="https://user-images.githubusercontent.com/82302520/201555435-61b2b766-3b0b-4aa3-81c2-a185dccd5e2b.png"  width="150" height="150"></p>
<br>

**Melly**는 장소 기반 추억 공유 SNS 서비스입니다. 코로나가 끝나갈 시점 사람들이 다시 집 밖으로 나와 추억을 쌓기 위해 지인들과 맛집, 전시회 등 여러 장소를 방문하기 시작했습니다. 저희는 설문조사를 통해 많은 사람들이 추억을 담은 사진을 단순히 핸드폰 갤러리에 보관해서 관리가 어렵다거나, 인스타 같은 모두가 볼 수 있는 플랫폼에 올리기는 꺼린다는 결과를 도출했습니다. 따라서 저희는 **사람들이 방문한 장소**를 기반으로 추억을 남기고, 유저가 원한다면 가족이나 친구처럼 **가까운 그룹과만 추억을 공유**할 수 있는 서비스를 제작했습니다.

### 🧑🏻‍💻 프로젝트 참여 인원
기획자1, 디자이너1, 프론트2, 백엔드1

### ⏰ 제작 기간
2022.9.1 ~ 2022.12.20

### 🧑🏻‍💻 담당한 분야
백엔드가 1명이었기에 초기 ERD 설계부터 기능개발, CI/CD 배포 구축까지 모두 경험해볼 수 있었습니다.

### ⚙️ 사용 기술
Java17, SpringBoot3.0, Spring Security, JPA, QueryDSL, MySQL, Redis, AWS EC2, AWS S3, Github Actions, Docker



### 📋 Wiki 목차
- 개요
  - [Use Case](https://github.com/CMC11th-Melly/Melly_Server/wiki/Use-Case)
  - [ERD](https://github.com/CMC11th-Melly/Melly_Server/wiki/ERD)
  - [System Architecture](https://github.com/CMC11th-Melly/Melly_Server/wiki/System-Architecture)
  - [MySQL Architecture](https://github.com/CMC11th-Melly/Melly_Server/wiki/MySQL-Architecture)
- 이력서 기반
  - [캐싱을 통한 조회 성능 향상](https://github.com/CMC11th-Melly/Melly_Server/wiki/%EC%BA%90%EC%8B%9C%EB%A5%BC-%EC%82%AC%EC%9A%A9%ED%95%9C-%EC%A1%B0%ED%9A%8C-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94)
  - [커서 페이징을 통한 조회 성능 향상](https://github.com/CMC11th-Melly/Melly_Server/wiki/Cursor-Paging)
  - [레디스 기반 분산락을 통한 데이터 정합성 보장](https://github.com/CMC11th-Melly/Melly_Server/wiki/Lock)
  - [로그인 로직 성능 개선 사례](https://github.com/CMC11th-Melly/Melly_Server/wiki/Peformance-Tuning)
  - [멀티 모듈 아키텍처 구현을 통한 기능간 응집성 강화](https://github.com/CMC11th-Melly/Melly_Server/wiki/Multi-Module-Architecture)
- 기타 고민 사항
  - 객체 지향
    - [Infra 모듈 객체 지향 설계 고민 사항](https://github.com/CMC11th-Melly/Melly_Server/wiki/Infra-%EB%AA%A8%EB%93%88-%EA%B0%9D%EC%B2%B4-%EC%A7%80%ED%96%A5-%EC%84%A4%EA%B3%84-%EA%B3%A0%EB%AF%BC-%EC%82%AC%ED%95%AD)
    - [Client 모듈 객체 지향 설계 고민 사항](https://github.com/CMC11th-Melly/Melly_Server/wiki/Client-%EB%AA%A8%EB%93%88-%EA%B0%9D%EC%B2%B4-%EC%A7%80%ED%96%A5-%EC%84%A4%EA%B3%84-%EA%B3%A0%EB%AF%BC-%EC%82%AC%ED%95%AD) 
  - REDIS
    - [토큰 저장용 Redis와 캐시용 Redis 분리를 통한 가용성 확보](https://github.com/CMC11th-Melly/Melly_Server/wiki/%ED%86%A0%ED%81%B0-%EC%A0%80%EC%9E%A5%EC%9A%A9-Redis%EC%99%80-%EC%BA%90%EC%8B%9C%EC%9A%A9-Redis-%EB%B6%84%EB%A6%AC%EB%A5%BC-%ED%86%B5%ED%95%9C-%EA%B0%80%EC%9A%A9%EC%84%B1-%ED%99%95%EB%B3%B4)
    - [서킷 브레이커를 사용한 Redis 분산 캐시 환경의 가용성 확보](https://github.com/CMC11th-Melly/Melly_Server/wiki/Circuit-Breaker%EB%A5%BC-%EC%82%AC%EC%9A%A9%ED%95%9C-Redis-%EC%BA%90%EC%8B%9C-%EC%84%9C%EB%B2%84-%EA%B0%80%EC%9A%A9%EC%84%B1-%EA%B5%AC%ED%98%84)
  - AOP
    - [AOP 기반 장소 추가 로직 분리를 통한 코드 가독성 향상](ㅁㄴㄹㄴㅁㅇㄹ)
  - Test
    - [Test Fixtures를 통한 테스트 가독성 향상](https://github.com/CMC11th-Melly/Melly_Server/wiki/Test-Fixtures%EB%A5%BC-%ED%86%B5%ED%95%9C-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B0%80%EB%8F%85%EC%84%B1-%ED%96%A5%EC%83%81)
