# git-practice

Git 브랜치 및 Pull Request 협업 실습

# Git 협업 실습

## 실습 내용

- 브랜치 생성
- Commit
- Push
- Pull Request
- Merge
- issue 실습

# Git 협업 작업 흐름 정리

## 전체 개발 흐름

Issue 등록 → 최신 코드 가져오기 → 작업 브랜치 생성 → 개발 및 Commit → Push → Pull Request → Code Review → Merge → Issue 종료 → 브랜치 정리

## STEP 01. Issue 등록

GitHub Repository의 Issues에서 작업을 등록한다.

- 작업 제목 및 설명 작성
- 작업 내용과 완료 기준 정리
- Issue 번호 확인

예시: `Issue #5`

## STEP 02. 최신 코드 가져오기

작업을 시작하기 전 기본 브랜치의 최신 코드를 가져온다.

```bash
git status
git switch main
git pull --ff-only origin main
```

- `git status` : 현재 작업 상태 확인
- `git switch main` : main 브랜치로 이동
- `git pull --ff-only origin main` : GitHub의 최신 main 코드 가져오기

※ 개인 연습 저장소에서는 `main`을 사용한다. TeamWell에서는 `develop`을 사용한다.

## STEP 03. 작업 브랜치 생성

Issue별로 독립적인 작업 브랜치를 생성한다.

형식:

```text
작업유형/이슈번호-작업명
```

명령어:

```bash
git switch -c docs/5-readme-update
```

브랜치 이름 구성:

| 구분          | 의미                             |
| ------------- | -------------------------------- |
| docs          | 작업 종류 (브랜치 유형)          |
| 5             | 연결된 GitHub Issue 번호         |
| readme-update | 작업 내용을 간단하게 표현한 이름 |

작업명은 Kebab Case(케밥 케이스)를 사용한다.

주요 브랜치 유형:

| 유형     | 의미                   |
| -------- | ---------------------- |
| feature  | 신규 기능 개발         |
| fix      | 버그 및 오류 수정      |
| refactor | 코드 구조 개선         |
| chore    | 개발 환경 및 설정 변경 |
| docs     | 문서 작성 및 수정      |
| test     | 테스트 작성 및 검증    |
| design   | UI/UX 및 스타일 작업   |
| perf     | 성능 개선              |

## STEP 04. 개발 및 변경 사항 확인

파일을 수정하고 저장한 뒤 변경 사항을 확인한다.

```bash
git status
git diff
```

- `git status` : 변경된 파일 확인
- `git diff` : 아직 Commit 대상으로 등록하지 않은 변경 내용 확인

## STEP 05. Commit 준비

수정한 파일을 Commit 대상으로 등록한다.

```bash
git add README.md
```

등록한 변경 내용을 확인한다.

```bash
git diff --cached
```

- `git add` : Commit 대상으로 등록
- `git diff --cached` : 등록된 변경 내용 확인

※ 실제 작업에서는 변경한 파일만 선택적으로 등록한다. 민감정보나 불필요한 파일이 포함되지 않았는지 확인한다.

## STEP 06. Commit

변경 내용을 로컬 Git 기록에 저장한다.

형식:

```text
type: 작업 내용 #이슈번호
```

예시:

```bash
git commit -m "docs: README 문서 수정 #5"
```

주요 Commit 유형:

| 유형     | 의미           |
| -------- | -------------- |
| feat     | 신규 기능 개발 |
| fix      | 오류 수정      |
| refactor | 코드 구조 개선 |
| chore    | 환경 설정 변경 |
| docs     | 문서 수정      |
| test     | 테스트 작성    |
| design   | 디자인 수정    |
| perf     | 성능 개선      |

- 작업 유형은 소문자로 작성한다.
- 작업 내용은 구체적으로 작성한다.
- 관련 Issue 번호를 포함한다.
- 하나의 Commit에는 가능한 하나의 목적을 담는다.

## STEP 07. Push

최초 Push:

```bash
git push -u origin docs/5-readme-update
```

- 로컬 작업 브랜치를 GitHub에 업로드한다.
- `-u` 옵션으로 로컬 브랜치와 원격 브랜치를 연결한다.

이후 같은 브랜치에서 추가 작업을 진행했다면 다음 명령어만 사용한다.

```bash
git status
git diff
git add README.md
git diff --cached
git commit -m "docs: README 내용 보완 #5"
git push
```

## STEP 08. Pull Request 등록

GitHub Repository에서 Pull requests → New pull request를 선택한다.

브랜치 설정:

| 항목    | 설정                 |
| ------- | -------------------- |
| Base    | main                 |
| Compare | docs/5-readme-update |

PR 작성 예시:

**제목**

```text
[DOCS] README 문서 수정
```

**설명**

```markdown
## 관련 Issue

Refs #5

## 변경 사항

- README 문서 수정
- 프로젝트 설명 추가

## 테스트

- [x] 변경 내용 확인
```

`Refs #5`는 Issue를 연결하지만 자동 종료하지 않는다.

병합과 동시에 Issue를 자동 종료하려면 다음과 같이 작성한다.

```text
Closes #5
```

## STEP 09. Code Review 및 Merge

PR에 등록된 변경 사항을 확인한다.

- Files changed에서 수정 내용 확인
- 오류 및 기존 기능 영향 확인
- 필요한 경우 수정 요청
- 검토가 완료되면 Merge pull request
- Confirm merge

※ 개인 저장소에서는 직접 변경 사항을 확인하는 연습을 한다. 팀 프로젝트에서는 팀원의 리뷰 승인 등 정해진 정책을 따른다.

## STEP 10. Issue 종료 및 브랜치 정리

`Closes #5`를 작성한 PR이 병합됐다면 Issue가 자동 종료된다.

수동 종료 방식이라면 기능 검증 후 Issue를 직접 Close한다.

병합 완료 후 로컬 브랜치를 정리한다.

```bash
git switch main
git pull --ff-only origin main
git branch -d docs/5-readme-update
```

GitHub의 원격 브랜치도 삭제하려면 다음 명령어를 실행한다.

```bash
git push origin --delete docs/5-readme-update
```

※ GitHub에서 PR 병합 후 원격 브랜치 자동 삭제가 설정되어 있다면 별도로 삭제할 필요가 없다.

---

## 핵심 주의사항

1. 작업 전 항상 최신 기본 브랜치를 가져온다.
2. main 또는 develop에서 직접 개발하지 않는다.
3. Issue별로 작업 브랜치를 생성한다.
4. Commit 전에 `git diff --cached`로 등록 내용을 확인한다.
5. Push 후 Pull Request를 통해 병합한다.
6. 병합 완료 후 로컬 및 원격 작업 브랜치를 정리한다.
7. API Key, 비밀번호, JWT Secret, 실제 개인정보 및 `.env` 파일을 커밋하지 않는다.
