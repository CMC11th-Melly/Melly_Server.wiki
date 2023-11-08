## ⚙️ 객체지향 설계

### ✅ Mail 모듈 내 객체 지향 설계
Mail 모듈은 크게 3가지 객체로 구성되어 있습니다.

![무제 drawio](https://github.com/CMC11th-Melly/Melly_Server/assets/82302520/e2fd8270-8b50-40e7-8cc9-226c1d63badd)

- EmailService : 다른 모듈에서 이메일 기능을 사용하기 위해 호출하는 인터페이스
- EmailSendClient : 메일 전송을 담당하는 인터페이스
- JavaMailSendClient : Java Mail 의존성을 통해 메일을 전송하는 구현체

**EmailService와 EmailSendClient 분리 이유**

Email을 전송한 후에는 DB에 메일 전송 히스토리를 저장하는 것과 같은 부가기능이 추가될 수 있습니다. 이메일을 전송하는 행위와 DB 액세스를 하는 행위는 서로 다른 기능이고, 하나의 객체가 모두 처리한다면 객체지향의 **단일 책임 원칙**에 위배된다 생각했습니다. 따라서 EmailService는 이메일 전송 외의 로직을 추가할 수 있도록 변경하고, 실질적 이메일 전송만 담당하는 EmailSendClient를 분리했습니다.

**JavaMailSendClient의 접근지시자 package default로 변경**


### ✅ Client 모듈 내 객체 지향 설계