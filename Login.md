## Login 기능 구현 하기
- 예상 시나리오
     - Account Entity에 password Column이 존재
     - PasswordEncoder interface (encode, matches)
     - password 저장 시 단 방향 암호화 후 저장 (encode)
     - Login시 requestBody에 raw password와 DB에 저장된 encoding된 password를 비교 (matches)
     - 두 값이 같다면 jwt token 발급 후 responseBody에 담고 응답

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


### PasswordEncoder를 Bean으로 등록

- Appconfiguration.java
``` java
@Configuration
public class AppConfiguration {

    @Bean
    public PasswordEncoder passwordEncoder() {
        return PasswordEncoderFactories.createDelegatingPasswordEncoder();
    }
}
```

- PasswordEncoderFactories의 createDelegatingPasswordEncoder method JavaDoc
```
	/**
	 * Creates a {@link DelegatingPasswordEncoder} with default mappings. Additional
	 * mappings may be added and the encoding will be updated to conform with best
	 * practices. However, due to the nature of {@link DelegatingPasswordEncoder} the
	 * updates should not impact users. The mappings current are:
	 *
         */
         public static PasswordEncoder createDelegatingPasswordEncoder() {
         
         }
```
- Default로 DelegatingPasswordEncoder가 생성되는것을 볼 수 있습니다.
