# **💬 Branch Convention**

## gitflow

- `main` - 배포
- `develop` - 기능이 돌아가는 코드
- `feat` - 기능 개발
    - `feat/{부모이슈}/{자식이슈}`

:: `feat` →  `기능 개발` → `develop` → `QA 테스트` → `main` → `배포`

## Branch Naming

`main` 

`develop`

`feat/{이슈번호}`

### Reference

[[Git Flow VS Github Flow](https://velog.io/@gmlstjq123/Git-Flow-VS-Github-Flow)](https://velog.io/@gmlstjq123/Git-Flow-VS-Github-Flow)

---

# **Commit Convention**

- feat (feature)
- fix (bug fix)
- docs (documentation)
- style (formatting, missing semi colons, …)
- refactor
- test (when adding missing tests)
- chore (when changing any dependencies)

```kotlin
	{커밋 타입}: {커밋 메시지}
	
	- {커밋 설명(optional)}
```

```flow
	refactor: 멤버 로그인 방식 변경
	
	- 기존의 세션/쿠키 방식을 JWT 방식으로 변경합니다.
```

### Reference

https://gist.github.com/stephenparish/9941e89d80e2bc58a153

---

# ISSUE Convention

- Assignee, Label, Issue Type, Project, Milestone을 설정한다.

```kotlin
[{BE/AN}][{이슈타입}]: {이슈제목}
```

```kotlin
[AN][feat]: 로그인 기능 구현
```

### Implement

```flow
## 🤷 구현할 기능
<!-- 어떤 기능을 구현할 계획인지 설명해주세요 -->

## 💬 구현 배경
<!-- 해당 기능을 구현하게 된 배경을 간단히 설명해주세요 -->

<!--
## 🐥 부모 이슈
- close #{Issue Number}
  -->

## 🔨 상세 작업 내용
<!-- 작업 체크리스트를 작성해주세요 -->

- [ ] To-do
- [ ] To-do
- [ ] To-do

## 📄 참고 사항 (Optional)
<!-- 그 밖에 참고할 사항이 필요하다면 첨부해주세요 -->
```

### Problem

```markdown
## 💬 배경
<!-- 이슈를 생성하게 된 배경을 간략하게 소개해주세요 -->

## 💥 문제상황
<!-- 문제 상황을 최대한 자세히 설명해주세요 -->

## 💡 해결방안
<!-- 예상되는 해결 방안을 제시하거나, 질문을 남겨주세요 -->

## ✅ TODO
- [ ]
- [ ]
```

---

# PR Convention

- Reviewers, Assignees, Labels, Projects, Milestone을 설정한다.
    - Reviewers는 팀 단위로 Request 하도록 한다.

```kotlin
[{BE/AN}][{PR타입}]: {PR제목}
```

```flow
## 🔗 관련 이슈
<!-- 이슈 번호를 입력하세요 -->
- close #{Issue Number}

## 📝 작업 내용
<!-- 무엇을 개발했는지 간단히 설명해주세요 -->

### 주요 변경사항
<!-- 어떤 사항들이 변경되었는지 설명해주세요 -->
1. 
2. 
3. 

## 📸 스크린샷 (Optional)
<!-- 구현 사항이 포함된 스크린샷을 첨부해주세요 -->

```

### Reference

https://yeoonjae.tistory.com/entry/Project-Github-PR-merge-%EC%8B%9C-issue-%EC%9E%90%EB%8F%99-close-%EB%B0%A9%EB%B2%95