# 📦 기술 스택 개요 (Tech Stack Overview)

## Retrofit
- 복잡한 HTTP API 요청을 간결하고 직관적으로 처리하기 위해 사용
- @GET , @POST 등의 Annotation 기반으로 API 호출을 구성할 수 있음

## OkHttp
- Retrofit 내부에서 동작하는 HTTP 클라이언트 라이브러리
- Interceptor를 활용하여 로그 출력, 헤더 추가, 인증 처리 등을 효율적으로 처리 가능

## Serializable
- 네트워크 전송 및 저장을 위한 객체 직렬화에 사용
- Kotlin의 nullable 타입도 안전하게 직렬화 가능하여 데이터 손실을 방지함

## JUnit 5
- 단위 테스트를 위해 사용되는 테스트 프레임워크
- 테스트 수업에서 학습한 내용을 기반으로 실습 진행
- 다양한 Assertion과 테스트 생명주기 기능으로 효율적인 테스트 가능

## Espresso
- Android UI 테스트 자동화를 위한 테스트 프레임워크
- 사용자 인터랙션(버튼 클릭, 텍스트 입력 등)을 시뮬레이션하여 UI 안정성 확보

## MockK
- Kotlin 전용 Mocking 라이브러리
- Kotlin의 코루틴, 확장 함수, object mocking 등에 최적화되어 있음
- 빠른 테스트 구성과 의존성 대체가 가능하여 단기 프로젝트나 데드라인 업무에 효과적

## T map
- 장소 통합 검색 및 위치 검색을 용이하게 지원하는 API
- 백엔드와의 경로 탐색 기술 통일을 위함