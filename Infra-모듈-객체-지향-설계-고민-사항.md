## ⚙️ Infra 모듈 객체 지향 설계 고민 사항

### ✅ Overview
Infra 디렉토리는 File, Mail, Notification 3개의 모듈로 세분화됩니다. 기능에 따라 모듈을 분리함으로써 라이브러리 의존성을 응집할 수 있고 독립적인 확장이 가능합니다. Infra 모듈을 구현할때는 **구체 기술의 유연한 확장**에 집중했습니다.

<img width="452" alt="스크린샷 2023-11-13 오전 10 47 42" src="https://github.com/CMC11th-Melly/Melly_Server/assets/82302520/c3473715-2534-45ed-ae39-18e719b7ed2b">


### ✅ Implementation

3가지 모듈 모두 같은 고민 사항에 초점을 두고 제작했기에 예시로 **Mail 모듈**을 분석합니다.

Mail 기능은 외부 모듈과 소통하며 메일 전송 이외에 부가 로직을 처리할 수 있는 `EmailService`와 메일 전송 기능만을 수행하는 `EmailSendClient`로 구성되어 있습니다. EmailSendClient는 Java Mail 기반이 될 수도 있고 AWS SES 기반이 될 수도 있기에 인터페이스를 통해 다형성을 구현했습니다.

코드 링크 : [EmailService.java](https://github.com/CMC11th-Melly/Melly_Server/blob/develop/infra/mail/src/main/java/cmc/mellyserver/mail/EmailService.java)
```java
@Component
@RequiredArgsConstructor
public class EmailService {

  private final EmailSendClient emailSendClient;

  public void send(String subject, String content, String... to) {
      emailSendClient.sendMail(subject, content, to);
  }

}
```
구현 객체인 `JavaMailSendClient`의 경우 **Package Default** 접근 지시자를 통해 외부에서 구체 기술에 의존하는걸 방지했습니다.

코드 링크 : [JavaMailSendClient.java](https://github.com/CMC11th-Melly/Melly_Server/blob/develop/infra/mail/src/main/java/cmc/mellyserver/mail/client/JavaMailSendClient.java)
```java
// Package Default 접근 지시자로 외부에서 임의로 JavaMailSendClient에 접근하는걸 막음
@Component
@RequiredArgsConstructor
class JavaMailSendClient implements EmailSendClient {

  private final JavaMailSender mailSender;

  @Override
  public void sendMail(String subject, String content, String... receivers) {
	log.info("{} send mail to {}", subject, receivers);
	mailSender.send(createMessage(subject, content, receivers));
  }
}
```
