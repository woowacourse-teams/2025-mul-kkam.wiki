# 안드로이드 프로젝트 단위 테스트 중심 자동화 전략

## 📌 개요

이 문서는 **우테코 레벨 3 진행** 상황에서 프로젝트 규모가 작고 리소스가 제한적인 상황을 고려하여, **단위 테스트(Unit Test) 중심**으로 작성된 테스트 전략입니다.

**JUnit5, MockK, AssertJ**를 활용하여 빠르게 로직 검증을 수행하고, 유지보수가 용이한 테스트 환경을 목표로 합니다.

---

## 🎯 목표

- 핵심 비즈니스 로직의 안정성 확보
- 기능 변경 및 리팩터링 시 버그 조기 발견
- CI 환경에서 빠르게 테스트 실행
- 테스트 코드 유지보수 비용 최소화

---

## 🔹 테스트 접근 방식

```
  ▲
  │   (Optional) UI 테스트 (E2E) — Espresso, Jetpack Compose Testing
  │   [느림, 유지보수 비용↑, 사용자 흐름 검증]
  │
  │   (Optional) 서비스/통합 테스트 — Retrofit, Room, Repository
  │   [빠름, 모듈 간 연동 검증]
  │
  │   단위 테스트 — JUnit, MockK
  │   [매우 빠름, 로직 단위 검증, 버그 조기 발견]
  ▼

```

> 현재 단계에서는 단위 테스트를 테스트 전략의 90% 이상으로 구성하고,
> 
> 
> UI/통합 테스트는 프로젝트 성장 이후 점진적으로 추가합니다.
> 

---

## 1️⃣ 단위 테스트 (Unit Test)

**목표:** 로직 단위의 동작을 빠르고 안정적으로 검증

### 테스트 범위

- **ViewModel**
    - 상태(State) 업데이트 로직 검증
    - LiveData / StateFlow 값 변경 검증
- **Repository**
    - API 응답 처리 및 Domain 변환 로직
    - 캐싱/데이터 선택 로직
- **Util / Extension**
    - 날짜 변환, JSON 파싱, Validation 함수
- **상태 전환 로직**
    - 조건 분기 동작 검증 (예: 네트워크 상태에 따른 UI 상태 변화)

### 권장 도구

- **JUnit5** : 최신 테스트 프레임워크
- **MockK** : 가볍고 Kotlin 친화적인 Mock 라이브러리
- **AssertJ** : 가독성 높은 assertion 문법

---

## 🛠 테스트 작성 가이드

1. **테스트 네이밍 규칙**
    - `given_when_then` 패턴 사용
    예: `givenEmptyList_whenFetchData_thenReturnEmptyList`
2. **단위 격리**
    - 네트워크, DB 등 외부 의존성은 Mock/Fake 객체로 대체
3. **상태 검증**
    - 값 검증 + 상태 변화(Event)까지 함께 검증
4. **테스트 코드 구조**
    - 프로젝트 파일 구조와 통일

---

## 📊 테스트 실행 전략

- **실행 주기**
    - 모든 커밋 & Pull Request 시 실행 (CI/CD)
- **실행 속도**
    - 단위 테스트만으로 1분 이내 실행 목표
- **커버리지 목표**
    - 100%

---

## 🚀 CI/CD 적용

- **GitHub Actions 예시**

```yaml
name: Android CI

on:
  pull_request:
    branches: [ "develop" ]
    paths:
      - 'android/**'

jobs:
  build:
    runs-on: ubuntu-latest
    
    defaults:
      run:
        working-directory: ./android

    steps:
    - uses: actions/checkout@v4
    
    ~ 중략 ~
    
    - name: Perform Gradle Test
      run: ./gradlew clean test
```

## **💡 결론**

개발 사이클을 빠르게 가져가기 위해 단위 테스트를 중심으로 최대한의 안정성을 확보하고,

프로젝트 규모에 맞춰 통합 테스트와 UI 테스트를 점진적으로 보강할 예정이다.