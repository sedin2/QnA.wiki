## Login 기능 구현 하기

### Spring Security Dependency 추가 하기
- 먼저 build.gradle에서 Springboot version을 확인
- SpringBoot version 2.7.1

```
plugins {
    // Asciidoctor
    id "org.asciidoctor.jvm.convert" version "3.3.2"

    id 'org.springframework.boot' version '2.7.1'
    id 'io.spring.dependency-management' version '1.0.11.RELEASE'
    id 'java'
}
```

- spring 공식문서에서 Dependency Versions를 확인
- [Dependency Versions](https://docs.spring.io/spring-boot/docs/2.7.1/reference/html/dependency-versions.html#appendix.dependency-versions)

![image](https://user-images.githubusercontent.com/53131108/186834684-481b65c7-7777-43c7-b572-ef3615536986.png)

- Spring Security Version 5.7.2 채택
