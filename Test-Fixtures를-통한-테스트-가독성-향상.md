## ⚙️ Test Fixtures를 통한 테스트 가독성 향상

### ✅ Overview
테스트 코드 작성 시 미리 데이터셋을 준비해야 하는 경우가 대부분입니다. Given/When/Then 패턴에서는 Given절에 해당하는 내용입니다. 이때 엔티티를 생성하는 코드가 테스트 코드 내에 침투하면 Given절의 길이가 장황해지고 테스트 코드의 가독성이 떨어집니다. 이때 `Fixture`라는 helper 클래스를 사용해서 엔티티 생성 코드를 간소화 할 수 있습니다.
### ✅ Implementation

엔티티 생성에 필요한 빌더와 상수값들을 Fixtures라는 클래스 내부로 응집화 할 수 있습니다.

코드 링크 : [UserFixtures.java](https://github.com/CMC11th-Melly/Melly_Server/blob/develop/storage/db-core/src/testFixtures/java/fixtures/UserFixtures.java)
```java
public abstract class UserFixtures {

	/* 모카 */
	public static final String 모카_이메일 = "mocha@naver.com";

	public static final String 모카_닉네임 = "모카";

	public static final String 모카_프로필 = "/mocha.png";

	public static User 모카() {

		return User.builder()
			.nickname(모카_닉네임)
			.email(모카_이메일)
			.profileImage(모카_프로필)
			.provider(Provider.DEFAULT)
			.roleType(RoleType.USER)
			.userStatus(UserStatus.ACTIVE)
			.build();
	}
}
```
Fixtures를 사용하는 테스트 코드에서는 가독성 높은 Given절을 유지할 수 있습니다.

코드 링크 : [PlaceServiceTest.java](https://github.com/CMC11th-Melly/Melly_Server/blob/develop/core/core-api/src/test/java/cmc/mellyserver/domain/place/integration/PlaceServiceTest.java)
```java
@DisplayName("사용자의 메모리가 하나 이상 존재하는 장소들을 조회한다")
@Test
void 사용자의_메모리가_하나이상_존재하는_장소들을_조회한다() {

	// given
	User 모카 = userRepository.save(UserFixtures.모카()); // 데이터셋 세팅 하는 부분의 가독성을 향상시킬 수 있음
	User 머식 = userRepository.save(UserFixtures.머식());

	Place 스타벅스 = placeRepository.save(PlaceFixtures.스타벅스());
	Place 이디야 = placeRepository.save(PlaceFixtures.이디야());

	memoryRepository.save(Memory.builder().userId(모카.getId()).placeId(스타벅스.getId()).title("스타벅스 방문!").build());
	memoryRepository.save(Memory.builder().userId(머식.getId()).placeId(이디야.getId()).title("이디야 방문!").build());

	// when
	List<MarkedPlaceResponseDto> result = placeService.displayMarkedPlace(모카.getId(), null);

	// then
	assertThat(result).hasSize(1);
}
```

### ✅ java-text-fixtures 플러그인 사용

Gradle의 implementation을 사용해서 다른 모듈을 import하면 해당 모듈의 의존성을 Compile 타임에 사용할 수 있습니다. 프로덕션 코드는 import가 가능하지만 test 디렉토리의 코드는 import가 불가능합니다. 해당 문제를 해결하기 위해 `java-text-fixtures` 플러그인을 사용했습니다.

참고 링크 : [토스페이먼츠 기술 블로그](https://toss.tech/article/how-to-manage-test-dependency-in-gradle)
