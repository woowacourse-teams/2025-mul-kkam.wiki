## Package

```kotlin
data
    ㄴremote
        ㄴservice
        ㄴmodel
    ㄴlocal

ui
    ㄴbinding
    	ㄴBindingActivity.kt
    ㄴmovie
    	ㄴadapter
    		ㄴMovieAdapter.kt
    		ㄴMovieDiffUitl.kt
    		ㄴMovieViewHolder.kt
    		ㄴAdvertisementViewHolder.kt
    	ㄴMovieActivity.kt
    	ㄴMovieViewModel.kt

di
    ㄴNetworkInjection.kt
    ㄴDatabaseInjection.kt

util
    ㄴStringExtensions.kt
```

## Factory Method

1. 여러 activity에서 들어올 때 각자 intent를 생성하는 것이 아닌, 하나의 intent를 돌려 쓸 수 있다.
2. 보내는 쪽이 아닌, 받는 activity에서 어떤 데이터를 받을지 명시한다.

```kotlin
fun newIntent(context: Context): Intent = Intent(context, CartActivity::class.java)
```

```kotlin
fun newIntent(
    context: Context,
    productId: Long,
): Intent =
    Intent(context, ProductDetailActivity::class.java).apply {
        putExtra(KEY_PRODUCT_ID, productId)
    }
```

## Util

- Binding을 위한 Activity와 Fragment만 추상화한다.

```kotlin
open class BindingActivity<BINDING : ViewBinding>(
    val bindingInflater: (LayoutInflater) -> BINDING,
) : AppCompatActivity() {
    private var _binding: BINDING? = null
    val binding get() = _binding!!

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        _binding = bindingInflater(layoutInflater)
        enableEdgeToEdge()
        initViewPadding()
    }

    private fun initViewPadding() {
        ViewCompat.setOnApplyWindowInsetsListener(binding.root) { view, insets ->
            val systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars())
            view.setPadding(systemBars.left, systemBars.top, systemBars.right, systemBars.bottom)
            insets
        }
    }

    override fun onDestroy() {
        super.onDestroy()
        _binding = null
    }
}
```

```kotlin
open class BindingFragment<BINDING : ViewBinding>(
    private val bindingInflater: (LayoutInflater, ViewGroup?, Boolean) -> BINDING,
) : Fragment() {
    private var _binding: BINDING? = null
    val binding get() = _binding!!

    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?,
    ): View {
        _binding = bindingInflater(inflater, container, false)
        return binding.root
    }

    override fun onDestroyView() {
        super.onDestroyView()
        _binding = null
    }
}
```

- 이미지 로딩 함수, 뷰 가시성 변경
    - Glide → Coil로 라이브러리가 바뀐다면?
    - 매번 if와 visibility를 적어줘야 한다면?
- 확장 함수 파일 네이밍 컨벤션
    - 각 변수형에 따른 네이밍을 사용한다.
        - ex) StringExtensions, IntExtensions
    - 여러 변수형에서 사용되는 함수들은 `CommonExtensions` 로 분리한다.

## Observer Pattern

- ViewBinding으로 코드를 구성한다
    - DataBinding 위주의 미션을 진행하였기 때문에, ViewBinding도 사용해 보며 다양한 바인딩 방법을 체험
    - DataBinding은 유지보수 단계에 접어들었기 때문에 ViewBinding을 활용
- observe 함수 구성
    - Activity 내부에 `initObservers()` 함수로 분리한다.
    - 각 observe 함수는 단일 책임 원칙을 준수한다.
- 단발성 이벤트 처리 방식
    - 강의 자료에 포함된 SingleLiveData를 활용한다.

## Const Value

- 일반 변수와의 구별을 위해 `Upper Snake Case`를 사용한다.
- 상수가 동반 객체가 아닌 최상단에 존재하는 경우에는 가독성을 위해 코드 맨 위에 위치시킨다.

```kotlin
private const val KEY_PRODUCT_ID: String = "PRODUCT_ID"
private const val DEFAULT_PRODUCT_COUNT: Long = 1L
```

## Custom accessor VS Function

- 정보에 사칙연산 이외의 가공이 들어가거나 조건이 포함되면 **function**
- 상태나 값 등 정보에서 사칙연산 등이 포함되어 가져오는 개념이면 **custom accessor**

```kotlin
val totalPrice: Int
    get() = a + b

fun getTotalPrice(): Int {
    if (a < b) return a + b
    else return a - b
}
```

## 매핑 함수

- 변환 대상 Model이 있는 파일의 최상위 함수로 둔다.
    - 가독성 개선을 위함
    - ex) `Movie.toData()`, `MovieResponse.toDomain()`

## Activity 기본 함수

- initXXX
    - Activity 생성시 초기화가 필요한 동작들은 init 함수를 통해 진행된다.
    - ex) initObservers(), initView(), initMoviesContainer()
- updateXXX
    - 보여주는 값을 변경하는 함수
- showXXX
    - 스낵바, 토스트 등을 보여주는 함수
    - ex) showErrorMessage(),  showBottomSheetDialog()

## ViewModel 기본 함수

- loadXXX
    - 데이터를 불러오는 함수
    - fetch라는 네이밍은 서버에 의존된 성향이 강해보임
- saveXXX
    - 데이터를 저장하는 함수
- updateXXX
    - 변수 값을 변경하는 함수

## Service 기본 함수

- Retrofit 어노테이션 네이밍에 따름
    - get, post, patch, delete 등…

## Class Layout

- 프로퍼티 → init 블록 → 부 생성자 → 기타 함수 → 동반 객체
- 기타 함수
    - 사용하는 순서

```kotlin
class UserManager(private val userRepository: UserRepository) {

    // 🧩 프로퍼티
    private var currentUser: User? = null

    // 🚀 init 블록 (가장 먼저 실행되므로 가장 위에 위치)
    init {
        loadUserFromCache()
    }

    // 👷 부 생성자 (필요 시, init 블록 다음)
    constructor() : this(DefaultUserRepository())

    // ✅ 1. 가장 먼저 호출되는 퍼블릭 메서드
    fun login(username: String, password: String): Boolean {
        if (!isValidCredentials(username, password)) return false
        currentUser = userRepository.fetchUser(username)
        saveUserToCache(currentUser)
        return currentUser != null
    }

    // ✅ 2. login 내부에서 먼저 호출되는 순서대로 메서드 정렬
    private fun isValidCredentials(username: String, password: String): Boolean {
        return username.isNotBlank() && password.length >= 6
    }

    // ✅ 3. fetchUser()는 외부에서 처리하므로 생략 가능

    private fun saveUserToCache(user: User?) {
        // Save to local storage
    }

    // ✅ 4. logout() 이후 호출되는 순서
    fun logout() {
        currentUser = null
        clearCache()
    }

    private fun clearCache() {
        // Clear cached data
    }

    // ✅ 5. 마지막으로 loadUserFromCache()는 init 블록에서 가장 먼저 호출되므로 위에서 이미 정의함
    private fun loadUserFromCache() {
        // Load from storage
    }

    // ✅ 6. 기타 함수: 현재 상태 확인용
    fun isLoggedIn(): Boolean = currentUser != null

    // ✅ 7. Companion object: 항상 마지막
    companion object {
        private const val USER_KEY = "cached_user"
    }
}
```

## Resources

### Drawable

- 모서리가 둥근 사각형
    - <WHAT>_<WHERE>_<SHAPE>_<RADIUS>
    - ex) bg_common_rectangle_14dp
- 특정 부분만 모서리가 둥근 사각형
    - <WHAT>_<WHERE>_<SHAPE>_<CORNER>_<RADIUS>
    - ex) bg_common_rectangle_top_12dp, bg_add_schedule_rectangle_left_4dp

https://github.com/PRNDcompany/android-style-guide/blob/main/Resource.md

## Test

- 테스트 함수명은 최대한 구체적으로 작성한다.
- 테스트는 Bad Case와 Happy Case를 모두 작성한다.
- UI 테스트의 함수명은 다음과 같이 작성한다.
    - `fun 영화_제목_어쩌구()`
    - 단위 테스트의 함수명은 다음과 같이 작성한다.
- 기댓값은 `expected`, 실제값은 `actual`로 명시한다.
- `given, when, then` 주석을 활용한다.

```kotlin
@Test
fun `상품 선택 시 선택된 상품에 추가된다`() {
    // given
    val cartProduct =
        viewModel.products
	    .getOrAwaitValue()
            .first()
            .cartProduct
	
    // when
    viewModel.onSelectItem(cartProduct)
    val actual = viewModel.selectedProducts
	
    // then
    actual.contains(cartProduct)
}
```

## References

https://github.com/PRNDcompany/android-style-guide

[Coding conventions | Kotlin](https://kotlinlang.org/docs/coding-conventions.html#class-layout)(https://kotlinlang.org/docs/coding-conventions.html#class-layout)