## Login 기능 구현 하기
- 예상 시나리오
     - Account Entity에 password Column이 존재
     - PasswordEncoder interface (encode, matches)
          - default 생성 시 DelegatingPasswordEncoder
     - password 저장 시 단 방향 암호화 후 저장 (encode)
     - Login시 requestBody에 raw password와 DB에 저장된 encoding된 password를 비교 (matches)
     - matches 함수 리턴 값이 true 라면 jwt token 발급 후 responseBody에 담아 응답

### Spring Security Dependency 추가 하기
- 먼저 build.gradle에서 Springboot version을 확인
- SpringBoot version 2.7.1

```
plugins {
    // Asciidoctor
    id "org.asciidoctor.jvm.convert" version "3.3.2"

    id 'org.springframework.boot' version '2.7.1' // Spring Boot Version
    id 'io.spring.dependency-management' version '1.0.11.RELEASE'
    id 'java'
}

dependencies {
    /* another dependencies */

    // Spring Security 추가
    implementation 'org.springframework.security:spring-security-core:5.7.2'
    testImplementation 'org.springframework.security:spring-security-test:5.7.2'
}
```

- spring 공식문서에서 Dependency Versions를 확인
- [Dependency Versions](https://docs.spring.io/spring-boot/docs/2.7.1/reference/html/dependency-versions.html#appendix.dependency-versions)

![image](https://user-images.githubusercontent.com/53131108/186834684-481b65c7-7777-43c7-b572-ef3615536986.png)

- Spring Security Version 5.7.2 채택


### PasswordEncoder

1. Appconfiguration.java
     - Bean으로 등록 해줍니다.
``` java
@Configuration
public class AppConfiguration {

    @Bean
    public PasswordEncoder passwordEncoder() {
        return PasswordEncoderFactories.createDelegatingPasswordEncoder();
    }
}
```

2. PasswordEncoderFactories의 createDelegatingPasswordEncoder method JavaDoc
     - default PasswordEncoder로 encodingId를 bcrypt를 가지는 DelegatingPasswordEncoder가 생성되는것을 볼 수 있습니다.
```
	/**
	 * Creates a {@link DelegatingPasswordEncoder} with default mappings. Additional
	 * mappings may be added and the encoding will be updated to conform with best
	 * practices. However, due to the nature of {@link DelegatingPasswordEncoder} the
	 * updates should not impact users. The mappings current are:
	 *
         */
         public static PasswordEncoder createDelegatingPasswordEncoder() {
         	String encodingId = "bcrypt";
                /* ... */
         }
```

#### PasswordEncoder encode 테스트
     - log를 찍어보면 rawPassword가 bcrypt PasswordEncoder를 가지고 인코딩을 한 것을 볼 수 있습니다.
``` java
@Slf4j
class PasswordEncodingTest {

    private PasswordEncoder passwordEncoder;

    @BeforeEach
    void init() {
        passwordEncoder = PasswordEncoderFactories.createDelegatingPasswordEncoder();
    }

    @Test
    void passwordEncode() {
        final String rawPassword = "password";
        String encodingPassword = passwordEncoder.encode(rawPassword);

        log.debug(rawPassword);
        log.debug(encodingPassword);

        assertThat(rawPassword).isNotEqualTo(encodingPassword);
    }
}
```
![image](https://user-images.githubusercontent.com/53131108/187131295-7d5898c9-7903-4c97-be83-6ccc993d17c8.png)

#### PasswordEncoder matches 테스트
``` java
    @Test
    void passwordMatch() {
        final String password = "password";
        String encodingPassword = passwordEncoder.encode(rawPassword);

        // 일치하는 비밀번호일 때
        assertThat(passwordEncoder.matches(password, encodingPassword)).isTrue();

        final String changedPassword = "change";

        // 일치하지 않는 비밀번호일 때
        assertThat(passwordEncoder.matches(changedPassword, encodingPassword)).isFalse();
    }
```
![image](https://user-images.githubusercontent.com/53131108/187158831-a3d7116f-bdd9-45df-9ddc-c5215d99b09c.png)
