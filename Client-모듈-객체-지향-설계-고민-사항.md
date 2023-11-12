## ⚙️ Client 모듈 객체 지향 설계 고민 사항

### ✅ Overview
현재 프로젝트에서 OAuth 기반 인증을 제공하고 종류로는 카카오,네이버,구글,애플이 있습니다. OAuth 인증 수단은 차후 삭제되거나 페이스북 같이 새로운 수단이 추가될 수도 있습니다. 신규 추가에도 코드 수정을 최소화 할 수 있는 구조를 만들기 위해 고민했습니다.

### ✅ Factory 객체를 사용한 인증 클라이언트 조회

**전체 구성도**

![dsfd drawio](https://github.com/CMC11th-Melly/Melly_Server/assets/82302520/9ccfee01-73b5-4002-978b-5246ae53c1dd)


OAuth 제공사별 통신 클라이언트를 유연하게 선택하기 위해 LoginClient라는 공통 인터페이스를 구현하도록 했습니다.
- supports : 클라이언트가 어떤 OAuth 제공사인지 판별하는 메서드
- getUserData : OAuth 제공사 리소스 서버에서 데이터를 받아오는 메서드

코드 링크 : [LoginClient.java](https://github.com/CMC11th-Melly/Melly_Server/blob/develop/clients/client-auth/src/main/java/cmc/mellyserver/clientauth/LoginClient.java)

```java
public interface LoginClient {

  boolean supports(String provider);

  LoginClientResult getUserData(String accessToken);
}
```

`LoginClientFactory`에서는 find 메서드를 통해 원하는 Provider의 통신 클라이언트를 조회합니다. 이때 한번 조회한적이 있는 클라이언트는 빠르게 조회하기 위해 메모리 Map에 캐싱하는 방식을 채택했습니다.

코드 링크 : [LoginClientFactory.java](https://github.com/CMC11th-Melly/Melly_Server/blob/develop/core/core-api/src/main/java/cmc/mellyserver/auth/LoginClientFactory.java)
```java
@Component
@RequiredArgsConstructor
public class LoginClientFactory {

   private final List<LoginClient> loginClientList;

   /*
   한번 생성된 Client 객체를 런타임 내에 메모리상에 캐싱합니다
   */
   private final Map<Provider, LoginClient> factoryCache = new HashMap<>();

   public LoginClient find(Provider provider) {
	LoginClient loginClient = factoryCache.get(provider);
	if (loginClient != null) {
		return loginClient;
 	}

	loginClient = loginClientList.stream()
		.filter(client -> client.supports(provider.name()))
		.findFirst()
		.orElseThrow();

	factoryCache.put(provider, loginClient);
	return loginClient;
   }
}
```

**개선 효과**

해당 구조를 사용하면 차후 **FaceBookLoginClient**가 추가되더라도 사용하는 쪽(ex. OAuthService)의 코드는 변경될 일이 없습니다. Client를 자유롭게 추가할 수 있는 **개방성**과 사용하는 쪽의 코드를 수정하지 않아도 된다는 **폐쇄성**을 통해 객체지향 원칙의 **OCP**(개방 폐쇄 원칙)을 준수합니다. 

코드 링크 : [OAuthService.java](https://github.com/CMC11th-Melly/Melly_Server/blob/develop/core/core-api/src/main/java/cmc/mellyserver/auth/OAuthService.java)
```java
@Transactional
public OAuthResponseDto login(OAuthLoginRequestDto oAuthLoginRequestDto) {

  LoginClient loginClient = loginClientFactory.find(oAuthLoginRequestDto.getProvider()); // Provider를 통해 원하는 통신 클라이언트를 선택
  LoginClientResult socialUser = loginClient.getUserData(oAuthLoginRequestDto.getAccessToken()); // 통신 클라이언트를 통해 유저 데이터를 조회
  
  ... 
}
```

### ✅ 접근 지시자를 사용한 인증 클라이언트 외부 노출 방지
현재 프로젝트는 통신 클라이언트로 OpenFeign을 사용하고 있습니다. 하지만 전체 서비스 입장에서는 통신 클라이언트가 RestTemplate인지 OpenFeign인지는 관심사가 아닙니다. 사용하는 측에서는 통신 클라이언트를 감싸고 있는 Client 객체를 통해서만 외부와 통신을 진행하면 됩니다.

만약 OpenFeign의 접근 지시자를 public으로 설정하면 **타 모듈에서 OpenFeign을 그대로 사용할 수 있고, 타 모듈은 구체 통신 클라이언트에 의존하게 됩니다**. 만약 서비스의 통신 클라이언트를 WebClient로 변경한다면 OpenFeign을 직접 사용하는 측에서는 코드 수정이 필요해집니다. 따라서 OpenFeign 코드의 접근 지시자를 **package default**로 지정함으로써 타 모듈에게서 구체 통신 클라이언트를 숨겼습니다.

코드 링크 : [KakaoLoginApi.java](https://github.com/CMC11th-Melly/Melly_Server/blob/develop/clients/client-auth/src/main/java/cmc/mellyserver/clientauth/api/KakaoLoginApi.java)
```java
// package default로 접근 지시자를 설정
@FeignClient(name = "kakaoLogin", url = "${client.oauth.uri.kakao}")
interface KakaoLoginApi {

  @GetMapping(produces = MediaType.APPLICATION_JSON_VALUE, consumes = MediaType.APPLICATION_JSON_VALUE)
  KakaoResource call(@RequestHeader(value = "Authorization") String accessToken);
}
```

### ✅ 엔티티 대신 DTO 사용을 통한 모듈간 의존성 분리

Client 클래스는 기존에 `getUserData` 메서드 내에서 User 엔티티를 생성 후 반환하는 방식으로 구현됐었습니다.

코드 링크 : [KakaoClient.java](https://github.com/CMC11th-Melly/Melly_Server/blob/develop/clients/client-auth/src/main/java/cmc/mellyserver/clientauth/api/KakaoClient.java)
```java
public class KakaoClient implements LoginClient {

  private static final String AUTH_PREFIX = "Bearer ";

  private final KakaoLoginApi kakaoLoginApi;
  
  ...
  
  /*
  기존 코드는 getUserData 메서드가 User 엔티티를 반환함 
  */ 
  @Override 
  public User getUserData(String accessToken) {
     return kakaoLoginApi.call(AUTH_PREFIX + accessToken).toResult();
  }
}
```
이렇게 구현하기 위해서는 Compile 타임에 User 엔티티가 필요했기에 client-auth 모듈에서 db-core 모듈을 implementation했습니다. 
```gradle
dependencies {

    implementation 'org.springframework.cloud:spring-cloud-starter-openfeign'
    implementation 'io.github.openfeign:feign-hc5' // Open Feign의 클라이언트로 Apache HttpClient5를 사용합니다

    ...

    implementation project(":storage:db-core") // User 엔티티가 Compile 타임에 필요함
}
```

client-auth 모듈은 db-core 모듈 중 User 엔티티 하나만 필요함에도 모듈 전체를 컴파일 타임에 포함해야 합니다. 이는 결과적으로 컴파일 타임을 증가시킵니다. 따라서 User 엔티티를 반환하는 대신 DTO를 반환함으로써 db-core 모듈에 대한 의존성을 제거했습니다. 


