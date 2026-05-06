# Commit Convention

## 형식

```
<type>(<scope>): <subject>

<body>

<footer>
```

---

## Type

| 타입 | 설명 |
|------|------|
| `feat` | 새로운 기능 추가 |
| `fix` | 버그 수정 |
| `docs` | 문서 추가 / 수정 |
| `style` | 코드 포맷 변경 (로직 변경 없음) |
| `refactor` | 코드 리팩토링 |
| `test` | 테스트 코드 추가 / 수정 |
| `chore` | 빌드 설정, 패키지 업데이트 등 기타 작업 |

---

## Rules

- `subject`는 50자 이내로 작성
- 제목 끝에 마침표(`.`) 사용 금지
- 제목은 명령형으로 작성 (예: `Add` / `Fix` / `Update`)
- `body`는 한 줄당 72자 이내, 무엇을 왜 변경했는지 작성
- `footer`에는 관련 이슈 번호 기재 (예: `Closes #12`)

---

## Examples

```
feat(auth): Add login API

이메일과 비밀번호를 통한 로그인 기능을 추가했습니다.
JWT 토큰을 발급하여 세션을 관리합니다.

Closes #5
```

```
fix(README): Fix typo in installation guide
```

```
docs: Add COMMIT_CONVENTION.md
```
