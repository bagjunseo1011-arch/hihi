# Hackathon Monorepo

해커톤 프로젝트 모노레포입니다. 프론트엔드, 백엔드, 기획/디자인 파트로 구성됩니다.

## 구조

```
.
├── frontend/            # 프론트엔드 (스택 미정)
│   └── README.md
├── backend/             # 백엔드 (Java + Spring Boot)
│   └── README.md
└── docs/
    ├── planning/        # 기획 문서
    │   └── README.md
    └── design/          # 디자인 문서
        └── README.md
```

## 파트

| 파트 | 위치 | 스택 |
|------|------|------|
| 프론트엔드 | [`frontend/`](frontend/README.md) | 미정 |
| 백엔드 | [`backend/`](backend/README.md) | Java + Spring Boot |
| 기획 | [`docs/planning/`](docs/planning/README.md) | - |
| 디자인 | [`docs/design/`](docs/design/README.md) | - |

## 시작하기

각 파트별 상세 안내는 해당 디렉터리의 `README.md`를 참고하세요.

## 협업 규칙

- 작업은 브랜치를 파서 진행하고, PR로 병합합니다.
- 커밋 메시지는 간결하고 명확하게 작성합니다.
- 파트 간 인터페이스(API 명세 등)는 `docs/`에 문서화합니다.
