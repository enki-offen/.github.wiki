# Git commit 규칙

## 개요

이 문서는 이 프로젝트에서 commit 메시지를 작성하기 위한 규칙을 설명합니다. 이 규칙을 따라서 다른 사람들과 작업한다면 변경 사항과 그 목적을 명확하고 일관되게 기록할 수 있어 변경 내역을 관리하거나 이해하기가 더욱 쉬워집니다.

## 형식

```

<type>(<scope>): <short summary>

```

- **type**: 아래 표(“유형 및 설명”)에서 선택
- **scope** (선택 사항): 소문자 컴포넌트 또는 모듈 이름(공백 없음)
- **short summary**: 명령형 시제, 첫 단어 소문자, 50자 이하, 끝에 마침표 없음

!!! info "Git 커밋 메시지는 기술적으로 작성하세요."

    모든 기여자가 이해하기 쉽도록 간단하고 명확한 언어를 사용하세요.

## 본문(선택 사항)

제목과 본문 사이에 빈 줄을 추가하세요. (그래야 CLI Git에서 로그를 볼 때 원할 경우 간결하게 제목만 볼 수 있습니다.) 본문은 **한 줄당 72자** 단위로 줄 바꿈합니다.

또한 commit 메시지의 본문에는 아래와 같은 내용이 포함되어야 합니다.

- 변경된 사항과 그 이유
- 배경 또는 구현 세부사항
- 관련 이슈를 `#<번호>`로 참조 (동일 저장소의 이슈라면 자동으로 GitHub 웹 서비스에 의해 연결됩니다)

## 유형 및 설명

| Type       | 설명                                                                |
| ---------- | ------------------------------------------------------------------- |
| `feat`     | 새 기능을 도입 (feature)                                            |
| `fix`      | 버그 수정 또는 비정상 동작 해결 (bug fix)                           |
| `docs`     | 문서 변경만 (documentation)                                         |
| `style`    | 코드 스타일 또는 포맷 변경(기능적/실질적으로는 변경 없음) (styling) |
| `refactor` | 버그 수정이나 기능 추가가 아닌 코드 리팩터링 (refactoring)          |
| `test`     | 테스트 추가 또는 업데이트 (CI/CD/unit/... test)                     |
| `chore`    | 유지보수 작업(빌드, CI, 도구, 종속성 관리) (miscellaneous)          |

## 규칙

1. 타입, 스코프, 요약의 첫 단어는 모두 영문 **소문자**로 작성하세요.
2. 요약 끝에 마침표를 **사용하지 마세요**.
3. **명령형**을 사용하세요: 예시: “add” (과거형 “added”, 3인칭 단수 “adds” 사용 금지).
4. 요약은 **50자 이하**로 유지하세요(권장).
5. 제목(Subject)과 본문(Body)을 빈 줄 하나로 구분하세요. (`git log --oneline` 가독성 향상)
6. 본문은 **한 줄당 72자** 단위로 줄 바꿈하세요(권장).
7. 관련 이슈나 PR은 `#123` 형식으로 참조하세요.

## 예시

### ✅ 좋은 예

```

feat(api): add user-login endpoint

- The new `/login` route supports JWT-based authentication.
- Updates docs and tests for token expiration logic to match.
- Closes #42

```

```

fix: add encryption to the channel for OpenTelemetry

- Ensures that sensitive data is encrypted before transmission.
- Applies to all telemetry data sent to the server, with AES-256 encryption.

```

### ❌ 좋지 않은 예

```

Feat: Added login feature.

- solved #32

```

```

fix: corrected issue with UI.

```

```

chore(deps): update dependencies to latest versions.

```

_최종 업데이트: 2025년 6월 17일 by Garam Lee_
