# Backend

해커톤 프로젝트의 백엔드 파트입니다.

## 스택

- **언어**: Java (17 이상 권장)
- **프레임워크**: Spring Boot
- **빌드 도구**: Gradle

## 프로젝트 초기화

아직 Spring Boot 프로젝트가 초기화되지 않았습니다. [Spring Initializr](https://start.spring.io)에서 생성하거나 CLI로 스캐폴딩한 뒤 이 디렉터리에 넣으세요.

권장 초기 의존성 예시:

- Spring Web
- Spring Boot DevTools
- Spring Data JPA
- Validation

## 실행 (프로젝트 초기화 후)

```bash
# 프로젝트 루트가 backend/ 인 경우
./gradlew bootRun
```

## 빌드

```bash
./gradlew build
```

## 프론트엔드 연동

- 프론트엔드는 [`../frontend`](../frontend/README.md)를 참고하세요.
- API 명세는 [`../docs/planning`](../docs/planning/README.md)에 문서화합니다.
