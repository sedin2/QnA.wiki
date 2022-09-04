## Login 기능 구현 하기
- 서비스 구조
     - Account Entity에 password Column이 존재
     - PasswordEncoder interface (encode, matches)
          - default 생성 시 DelegatingPasswordEncoder
     - password 저장 시 단 방향 암호화 후 저장 (encode)
     - Login시 requestBody에 raw password와 DB에 저장된 encoding된 password를 비교 (matches)
     - matches 함수 리턴 값이 true 라면 jwt token 발급 후 responseBody에 담아 응답

### 1. Spring Security Dependency 추가 하기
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


### 2. PasswordEncoder

#### 2-1. Appconfiguration 에서 PasswordEncoder를 Bean으로 등록 합니다.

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
         /* PasswordEncoderFactories.java */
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

#### 2-2. PasswordEncoder encode 테스트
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

#### 2-3. PasswordEncoder matches 테스트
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

#### 2-4. PasswordEncoder는 그럼 어떻게 encode 할까?
- 먼저 Bean으로 등록하는 PasswordEncoderFactories의 createDelegatingPasswordEncoder method에 들어가면
     - encodingId를 bcrypt로 해서 DelegatingPasswordEncoder를 리턴 해준다.
     - DelegatingPasswordEncoder을 들어가 보자.
``` java
        /* PasswordEncoderFactories.java */
	public static PasswordEncoder createDelegatingPasswordEncoder() {
		String encodingId = "bcrypt";
		Map<String, PasswordEncoder> encoders = new HashMap<>();
		encoders.put(encodingId, new BCryptPasswordEncoder());
		encoders.put("ldap", new org.springframework.security.crypto.password.LdapShaPasswordEncoder());
		encoders.put("MD4", new org.springframework.security.crypto.password.Md4PasswordEncoder());
		encoders.put("MD5", new org.springframework.security.crypto.password.MessageDigestPasswordEncoder("MD5"));
		encoders.put("noop", org.springframework.security.crypto.password.NoOpPasswordEncoder.getInstance());
		encoders.put("pbkdf2", new Pbkdf2PasswordEncoder());
		encoders.put("scrypt", new SCryptPasswordEncoder());
		encoders.put("SHA-1", new org.springframework.security.crypto.password.MessageDigestPasswordEncoder("SHA-1"));
		encoders.put("SHA-256",
				new org.springframework.security.crypto.password.MessageDigestPasswordEncoder("SHA-256"));
		encoders.put("sha256", new org.springframework.security.crypto.password.StandardPasswordEncoder());
		encoders.put("argon2", new Argon2PasswordEncoder());
		return new DelegatingPasswordEncoder(encodingId, encoders); // encodingId = "bcrypt"
	}
```
- DelegatingPasswordEncoder에 들어오니 자기 자신의 생성자를 또 부르고 있다. 
- 해당하는 생성자 밑부분을 보니 idForEncode를 통해 passwordEncoder를 초기화 하고있다. 
- idForEncode는 위에서 default로 들어온 bcrypt이다. 
- BCryptPasswordEncoder를 사용하는것을 알 수 있다.
``` java
        /* DelegatingPasswordEncoder.java */
	public DelegatingPasswordEncoder(String idForEncode, Map<String, PasswordEncoder> idToPasswordEncoder) {
		this(idForEncode, idToPasswordEncoder, DEFAULT_ID_PREFIX, DEFAULT_ID_SUFFIX); // 밑에 생성자를 호출
	}

        public DelegatingPasswordEncoder(String idForEncode, Map<String, PasswordEncoder> idToPasswordEncoder,
			String idPrefix, String idSuffix) {
                /* ... */
		this.idForEncode = idForEncode;
		this.passwordEncoderForEncode = idToPasswordEncoder.get(idForEncode); // bcrypt를 키값으로 map에서 PasswordEncoder를 찾아오고 있다.
		this.idToPasswordEncoder = new HashMap<>(idToPasswordEncoder);
		this.idPrefix = idPrefix;
		this.idSuffix = idSuffix;
	}
```
- BCryptPasswordEncoder encode
     - rawPassword, salt를 인자로 BCrypt.hashpw 함수를 호출하여 encode 하는것을 볼 수 있다.
     - getSalt 함수의 JavaDoc을 보면 BCrypt.hashpw 함수에 사용하는 salt를 만든다 적혀있다.
     - BCrypt의 version, strength 두 인자를 가지고 salt를 만든다.
     - rawPassword와 만들어진 salt를 가지고 hashpw 함수로 encode 한다.
``` java
        /* BCryptPasswordEncoder.java */
	@Override
	public String encode(CharSequence rawPassword) {
		if (rawPassword == null) {
			throw new IllegalArgumentException("rawPassword cannot be null");
		}
		String salt = getSalt();
		return BCrypt.hashpw(rawPassword.toString(), salt);
	}

	/**
	 * Generate a salt for use with the BCrypt.hashpw() method
	 * @param prefix the prefix value (default $2a)
	 * @param log_rounds the log2 of the number of rounds of hashing to apply - the work
	 * factor therefore increases as 2**log_rounds.
	 * @return an encoded salt value
	 * @exception IllegalArgumentException if prefix or log_rounds is invalid
	 */
	private String getSalt() {
		if (this.random != null) {
			return BCrypt.gensalt(this.version.getVersion(), this.strength, this.random);
		}
		return BCrypt.gensalt(this.version.getVersion(), this.strength);
	}
```

#### 2-5. Bcrypt Hash 문자열의 구조
```
$2b$[cost]$[22 character salt][31 character hash]
```
```
/* Example */
$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy
 \/ \/ \____________________/\_____________________________/
Alg Cost       Salt                        Hash
```
- Alg: 해시 알고리즘 식별자 (bcrypt)
- Cost: Cost factor (210 ==> 1,024 rounds)
- Salt: 16바이트(128비트) 솔트, base64-encoded to 22 characters
- Hash: 24바이트(192비트) 해시, base64-encoded to 31 characters

#### Reference
- [Spring Boot Dependency Versions](https://docs.spring.io/spring-boot/docs/2.7.1/reference/html/dependency-versions.html#appendix.dependency-versions)
- [Spring Security Password Storage](https://docs.spring.io/spring-security/reference/features/authentication/password-storage.html#authentication-password-storage)
- [Bcrypt Wiki](https://ko.wikipedia.org/wiki/Bcrypt)