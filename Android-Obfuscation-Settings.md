<h2>1. 난독화 도입 배경</h2>
<h3>필요성</h3>
<p>서비스의 <strong>디컴파일 과정에서 발생하는 보안 취약점</strong>을 보완하기 위해 코드 난독화가 필요합니다. Android APK 파일은 역공학이 상대적으로 용이하여, 소스코드 보호 및 지적재산권 보호를 위한 추가적인 보안 조치가 요구됩니다.</p>
<h3>도구 선택</h3>

도구 | 선택 여부 | 사유
-- | -- | --
Proguard | ✅ 채택 | - 안정성과 성숙도가 높음


<ul>
<li>광범위한 커뮤니티 지원</li>
<li>상세한 설정 옵션 제공 |
| <strong>R8</strong> | ❌ 미채택 | - 러닝 커브가 높음</li>
<li>상대적으로 새로운 도구로 레퍼런스 부족 |</li>
</ul>
<h3>추가 고려사항</h3>
<ul>
<li><strong>유지보수성</strong>: 명확하고 직관적인 규칙 설정 가능</li>
<li><strong>디버깅 편의성</strong>: 문제 발생 시 트러블슈팅 자료 풍부</li>
<li><strong>호환성</strong>: 기존 라이브러리들과의 안정적인 호환성 보장</li>
</ul>
<h2>2. Proguard 설정 상세</h2>
<h3>설정 1: 메타데이터 보존</h3>
<pre><code>-keepattributes Annotation,Signature,InnerClasses,EnclosingMethod,SourceFile,LineNumberTable
</code></pre>
<p><strong>목적</strong>: 클래스와 메서드의 핵심 메타데이터 보존</p>
<p><strong>보존 항목</strong>:</p>
<ul>
<li><code>Annotation*</code>: 런타임 애노테이션 정보</li>
<li><code>Signature</code>: 제네릭 타입 정보</li>
<li><code>InnerClasses</code>, <code>EnclosingMethod</code>: 내부 클래스 구조 정보</li>
<li><code>SourceFile</code>, <code>LineNumberTable</code>: 디버깅 정보</li>
</ul>
<p><strong>필요 이유</strong>:</p>
<ul>
<li><strong>런타임 의존성</strong>: 애노테이션 기반 프레임워크 (DI, ORM 등)의 정상 작동</li>
<li><strong>리플렉션 호환성</strong>: 런타임 타입 검사 및 동적 객체 생성</li>
<li><strong>코틀린 메타데이터</strong>: 코틀린 특화 기능들의 정상 동작</li>
<li><strong>크래시 분석</strong>: Crashlytics 등에서 의미있는 스택트레이스 제공</li>
</ul>
<p><strong>조정 시점</strong>:</p>
<ul>
<li>극단적인 APK 크기 최적화가 필요한 경우에만 <code>SourceFile</code>, <code>LineNumberTable</code> 제거 고려</li>
<li>단, 이 경우 크래시 로그 분석이 어려워지므로 <strong>권장하지 않음</strong></li>
</ul>
<h3>설정 2: 카카오 SDK 모델 보호</h3>
<pre><code>-keep class com.kakao.sdk.**.model.* { ; }
</code></pre>
<p><strong>목적</strong>: 카카오 SDK 모델 클래스의 필드명과 타입 보존</p>
<p><strong>보존 범위</strong>:</p>
<ul>
<li>모든 필드와 타입 정보 유지</li>
<li>메서드는 난독화/최적화 허용</li>
</ul>
<p><strong>필요 이유</strong>:</p>
<ul>
<li><strong>네트워크 통신</strong>: JSON 직렬화/역직렬화 과정에서 필드명 참조</li>
<li><strong>SDK 내부 로직</strong>: 리플렉션을 통한 필드 접근 가능성</li>
<li><strong>데이터 무결성</strong>: 필드명 변경으로 인한 데이터 손실 방지</li>
</ul>
<p><strong>조정 시점</strong>:</p>
<ul>
<li>카카오 SDK 메이저 업데이트 시 패키지 경로 변경 반영</li>
<li>카카오 로그인 기능 미사용 시 해당 규칙 제거 가능</li>
</ul>
<h3>설정 3: WorkManager 호환성</h3>
<pre><code>-keepnames class * extends androidx.work.ListenableWorker
</code></pre>
<p><strong>목적</strong>: WorkManager 작업 클래스의 FQCN(Fully Qualified Class Name) 보존</p>
<p><strong>보존 범위</strong>:</p>
<ul>
<li>클래스명만 보존 (<code>keepnames</code>)</li>
<li>멤버 난독화/최적화는 허용</li>
</ul>
<p><strong>필요 이유</strong>:</p>
<ul>
<li><strong>작업 복원</strong>: 앱 재시작/시스템 리부팅 후 대기 중인 작업 복원</li>
<li><strong>데이터베이스 참조</strong>: WorkManager가 작업 정보를 DB에 클래스명으로 저장</li>
<li><strong>리플렉션 생성</strong>: 저장된 클래스명으로 Worker 인스턴스 동적 생성</li>
</ul>
<p><strong>조정 시점</strong>:</p>
<ul>
<li>커스텀 WorkerFactory 사용 시 생략 가능 (권장하지 않음)</li>
<li>기본 팩토리 사용 시 <strong>필수 유지</strong></li>
</ul>
<h3>설정 4: Kotlinx Serialization 보호</h3>
<pre><code>-keepclassmembers class **$$serializer { *; }
-keepnames class **$$serializer
</code></pre>
<p><strong>목적</strong>: Kotlinx Serialization이 생성하는 직렬화기 클래스 보호</p>
<p><strong>보존 범위</strong>:</p>
<ul>
<li><code>$$serializer</code> 클래스의 모든 멤버와 클래스명</li>
<li>컴파일 타임에 자동 생성되는 직렬화 로직</li>
</ul>
<p><strong>필요 이유</strong>:</p>
<ul>
<li><strong>코드 생성</strong>: <code>@Serializable</code> 애노테이션으로 자동 생성된 직렬화기</li>
<li><strong>경계 케이스</strong>: 폴리모픽 직렬화, 커스텀 컨텍스트 등 복잡한 케이스 대응</li>
<li><strong>안전 쿠션</strong>: 라이브러리 consumer-rules의 누락 부분 보완</li>
</ul>
<p><strong>조정 시점</strong>:</p>
<ul>
<li>릴리스 테스트에서 직렬화 문제가 없다면 제거 시도 가능</li>
<li>직렬화 오류 발생 시 유지하거나 더 세분화된 규칙으로 교체</li>
</ul>
<h3>설정 5: 로그 최적화</h3>
<pre><code>-assumenosideeffects class timber.log.Timber {
    public static *** d(...);
    public static *** i(...);
    public static *** w(...);
    public static *** e(...);
}
</code></pre>
<p><strong>목적</strong>: Timber 로그 호출을 완전히 제거하여 성능 및 크기 최적화</p>
<p><strong>제거 대상</strong>:</p>
<ul>
<li>Debug (<code>d()</code>)</li>
<li>Info (<code>i()</code>)</li>
<li>Warning (<code>w()</code>)</li>
<li>Error (<code>e()</code>) 로그 호출</li>
</ul>
<p><strong>효과</strong>:</p>
<ul>
<li><strong>DEX 크기 감소</strong>: 로그 관련 문자열과 호출 코드 제거</li>
<li><strong>런타임 성능</strong>: 로그 처리 오버헤드 완전 제거</li>
<li><strong>보안 강화</strong>: 민감한 로그 정보 노출 방지</li>
</ul>
<p><strong>주의사항 및 조정</strong>:</p>
<ul>
<li><strong>에러 로깅 필요 시</strong>: 릴리스에서도 에러 로그가 필요하다면 <code>e()</code> 제외</li>
<li><strong>크래시 분석 도구</strong>: Crashlytics 등과 Timber 연동 시 해당 로그 레벨 보존</li>
<li><strong>빌드 변형 분리</strong>: 디버그 빌드에서는 이 규칙 미적용</li>
</ul>
<pre><code>// build.gradle 예시
android {
    buildTypes {
        release {
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'),
                         'proguard-rules.pro'
        }
        debug {
            // 로그 제거 규칙 미적용
        }
    }
}
</code></pre>
<!-- notionvc: 3e3e51ce-20f9-4e59-8744-913d0d1107cb -->