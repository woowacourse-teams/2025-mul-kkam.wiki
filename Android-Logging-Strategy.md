<h1><strong>📄 MulKkam 앱 로깅 전략 문서</strong></h1>
<h2><strong>1. 목적</strong></h2>
<p>MulKkam 앱의 로깅은 <strong>안정성 확보</strong>, <strong>문제 원인 분석</strong>, <strong>서비스 개선</strong>을 목표로 합니다.</p>
<p>Firebase Crashlytics, Firebase Analytics, Timber를 조합해 <strong>효율적이고 구조화된 로깅</strong>을 구현합니다.</p>
<hr>
<h2><strong>2. 로깅 타입 정의</strong></h2>

Level | 설명 | 예시
-- | -- | --
ERROR | 치명적 오류. 즉시 수정 필요 | ANR, 앱 강제 종료, NullPointerException
WARN | 잠재적 오류. 추후 리팩터링 필요 | 네트워크 지연, API 응답 불안정
INFO | 주요 사용자 이벤트 | 온보딩 단계 진행, 결제 완료
DEBUG | 개발용 상세 로그 | 변수 값, 함수 실행 흐름 추적


<hr>
<h2><strong>3. 주요 로깅 상황</strong></h2>
<ol>
<li><strong>사용자 인증 &amp; 세션</strong>
<ul>
<li>로그인 시도, 성공/실패</li>
<li>로그아웃</li>
<li>토큰 갱신 결과</li>
</ul>
</li>
<li><strong>네트워크 요청 &amp; 응답</strong>
<ul>
<li>요청 URL, 파라미터(민감정보 제외)</li>
<li>응답 코드, 지연 시간</li>
<li>실패 원인</li>
</ul>
</li>
<li><strong>주요 사용자 행동</strong>
<ul>
<li>결제 버튼 클릭</li>
<li>화면 전환</li>
<li>검색 수행</li>
</ul>
</li>
<li><strong>에러 &amp; 예외</strong>
<ul>
<li>비정상 종료 원인</li>
<li>예외 스택 트레이스</li>
<li>복구 불가 오류</li>
</ul>
</li>
</ol>
<hr>
<h2><strong>4. 데이터 구조</strong></h2>
<pre><code class="language-kotlin">data class MulKkamLog(
    val timestamp: String, // UTC ISO8601
    val level: String,     // ERROR, WARN, INFO, DEBUG
    val event: String,     // user_auth, network, user_action, error 등
    val message: String,   // 사람이 읽을 수 있는 설명
    val userId: String?    // 게스트면 null
)
</code></pre>
<hr>
<h2><strong>5. 구현 규칙</strong></h2>
<ol>
<li><strong>JSON 직렬화 가능</strong>한 형태로 유지 (추후 분석 시스템 연동 대비)</li>
<li><strong>상수화</strong>로 오타 방지</li>
</ol>
<pre><code class="language-kotlin">companion object {
    const val LEVEL_ERROR = &quot;ERROR&quot;
    const val LEVEL_WARN = &quot;WARN&quot;
    const val LEVEL_INFO = &quot;INFO&quot;
    const val LEVEL_DEBUG = &quot;DEBUG&quot;

    const val EVENT_USER_AUTH = &quot;user_auth&quot;
    const val EVENT_NETWORK = &quot;network&quot;
    const val EVENT_USER_ACTION = &quot;user_action&quot;
    const val EVENT_ERROR = &quot;error&quot;
}
</code></pre>
<ol>
<li><strong>민감 정보는 기록 금지</strong> (비밀번호, 카드번호, 토큰 등)</li>
<li><strong>필요 시 Crashlytics에 예외 전송</strong></li>
</ol>
<pre><code>if (log.level == LogConstants.LEVEL_ERROR) {
    FirebaseCrashlytics.getInstance().recordException(Exception(log.message))
}
</code></pre>
<ol>
<li><strong>Analytics 이벤트와 병행 기록 가능</strong></li>
</ol>
<pre><code>Firebase.analytics.logEvent(log.event, Bundle().apply {
    putString(&quot;level&quot;, log.level)
    putString(&quot;message&quot;, log.message)
})
</code></pre>
<hr>
<h2><strong>6. 보존 정책</strong></h2>
<ul>
<li><strong>Crashlytics 기본 보존 주기</strong>: <strong>90일</strong></li>
<li>로그는 별도의 장기 보관 없이 Crashlytics 관리 정책에 따름</li>
</ul>
<hr>
<h2><strong>7. 기대 효과</strong></h2>
<ul>
<li><strong>일관성 있는 로그 형식</strong> → 분석 효율 향상</li>
<li><strong>중요 이벤트 누락 방지</strong> → 장애 대응 속도 향상</li>
<li><strong>Crashlytics·Analytics 통합 분석 가능</strong> → 서비스 개선 기회 확보</li>
</ul>
<!-- notionvc: 2261188b-3bac-4732-8694-7d0e959edde9 -->