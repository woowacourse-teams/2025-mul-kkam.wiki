<hr>
<h1><strong>1. 패키지 구조</strong></h1>
<h2><strong>1.1. CQRS with 도메인</strong></h2>
<pre><code>.
├── command
│   ├── post
│   │   ├── controller
│   │   ├── dto
│   │   ├── repository
│   │   └── service
│   └── user
│       ├── controller
│       ├── dto
│       ├── repository
│       └── service
├── common
│   ├── config
│   ├── entity
│   ├── exception
│   ├── infrastructure
│   ├── log
│   └── utils
└── query
    ├── post
    │   ├── controller
    │   ├── dto
    │   ├── repository
    │   └── service
    └── user
        ├── controller
        ├── dto
        ├── repository
        └── service
</code></pre>
<hr>
<h1><strong>2. 테스트 코드</strong></h1>
<h2><strong>2.1. 네이밍</strong></h2>
<h3><strong>2.1.1. @DisplayName</strong></h3>
<ul>
<li>형식 메서드명_성공여부_조건</li>
<li>메서드명은 @Nested 사용 시 클래스명으로 이동</li>
</ul>
<h3><strong>2.1.2. 성공여부 표기</strong></h3>
<ul>
<li>success</li>
<li>error</li>
</ul>

항목 | 규칙
-- | --
@Nested | ⭕
@DisplayName | 시나리오·조건·결과 명시


<hr>
<h1>13. 기타</h1>
<h2><strong>13.1. final 선언</strong></h2>
<ul>
<li>사용하지 않음</li>
</ul>
<h2><strong>13.2. 정적 팩토리 메서드</strong></h2>
<ul>
<li>사용하지 않음</li>
<li>도메인·DTO 생성 시 new 연산자 사용</li>
</ul>
<h2><strong>13.3. VO 사용</strong></h2>
<ul>
<li>미사용 → 필요 시 도입</li>
</ul>
<h2><strong>13.4. 상수</strong></h2>
<ul>
<li>대문자 + _</li>
</ul>
<h2><strong>13.5. 접근자·메서드 정렬</strong></h2>
<ol>
<li>public</li>
<li>protected</li>
<li>private</li>
</ol>
<p>호출 순서를 따라 배치.</p>
<hr>
<!-- notionvc: 70b110ca-a380-45cd-8cc8-3d7ef4634d97 -->