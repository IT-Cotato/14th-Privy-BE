
# PRIVY Backend

공유하기 전에 한 번 확인하는 개인정보 보호 서비스 PRIVY의 백엔드 API 서버입니다.

## Tech Stack

- Java 21
- Spring Boot
- Gradle (Groovy)

| 항목 | 상태 |
|---|---|
| Database | 팀 논의 후 결정 |
| ORM | 팀 논의 후 결정 |
| Authentication | 팀 논의 후 결정 |
| Deployment | 추후 결정 |

## Getting Started

### Requirements
- JDK 21

### Run

```bash
./gradlew bootRun
```

서버 실행 주소: `http://localhost:8080`

### Test

```bash
./gradlew test
```

### Build

```bash
./gradlew clean build
```

## Git Branch Strategy

| Branch | Purpose |
|---|---|
| `main` | 안정화된 코드 및 배포 기준 |
| `develop` | 개발 코드 통합 및 테스트 |
| `feat/*` | 신규 기능 개발 |
| `fix/*` | 버그 수정 |

## Development Workflow

1. `develop`에서 작업 브랜치를 생성합니다.
2. 작업 완료 후 원격 저장소에 Push합니다.
3. `develop`을 대상으로 Pull Request를 생성합니다.
4. 코드 리뷰 및 CI 확인 후 Merge합니다.
5. 배포는 검증된 코드를 `main`에 반영하는 방식으로 진행합니다.

## Collaboration Rules

- 작업은 개인 브랜치에서 진행합니다.
- `main`, `develop`에 직접 Push하지 않습니다.
- API 또는 DB 변경 사항은 FE·BE 팀과 공유합니다.
- 비밀번호, API Key 등 민감정보를 Git에 올리지 않습니다.
