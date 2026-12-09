# MVI (Model-View-Intent)
사용자 의도(Intent)를 값으로 받아 상태(Model)를 바꾸고, 그 상태를 화면(View)이 그리는 **한 방향 순환** 프레젠테이션 아키텍처 패턴. [[단방향 데이터 흐름 (Unidirectional Data Flow)]]의 한 구현.

- Intent: 사용자가 하려는 일을 나타낸 값 (`.refreshTapped`)
- Model: 도메인 모델이 아니라 화면이 그리는 **상태(State)**
- View: 상태를 그리는 쪽
- 언어 · 프레임워크 기능이 아닌 설계 패턴. MVC · MVVM과 같은 층위
- Apple 공식 용어 아님. 출처는 커뮤니티(Cycle.js · Android · TCA · ReactorKit)
- 2015 Cycle.js(André Staltz)에서 이름 붙음 → 2017 Android(Hannes Dorfmann)에서 대중화 → iOS는 ReactorKit(2017) · TCA(2020)가 같은 계열

### 왜 필요한가

MVC · MVVM에서 화면이 복잡해지면 상태가 **어디에 있는지**와 **어떻게 바뀌는지**가 함께 흩어진다.

- **상태가 흩어짐** → 같은 데이터의 원본이 여럿 생겨 SSOT가 깨지기 쉬움
- **변경 경로가 흩어짐** → 메서드 · 바인딩 · 콜백마다 상태를 직접 바꿔서 어디에서 변경하는지 보기 어려움
  - 누가 · 언제 · 왜 바꿨는지 추적 어려움
  - 비동기 응답 순서 꼬임
  - `isLoading == true`인데 `error`도 있는 불가능한 조합
- MVVM도 `@Published var state` 하나로 모으면 SSOT는 지켜짐. 그래도 변경 경로 문제는 남음

MVI는 상태를 **State 값 하나**에 모으고, 변경 입구를 **`send(Intent)` 하나**로 좁힌다.

- 얻는 것: 예측 가능성, 재현성(Intent 로그로 상태 재현), 테스트 용이성
- Redux 3원칙과 같은 구조: 단일 소스 / 상태는 읽기 전용(Intent로만 변경) / 순수 함수로 변경

**SSOT가 깨진 것과 반영 누락은 다르다**

- SSOT는 "원본이 최신이냐"가 아니라 **"원본이 몇 개냐"**의 문제
- reduce에서 상태 반영을 빠뜨린 경우 → 버그일 뿐 SSOT가 깨진 것은 아님
- MVI에서도 SSOT가 깨지는 경우
  - View가 Store의 목록을 `@State`에 복사해 들고 있음 → 원본 둘
  - `filteredItems` 같은 파생값을 State에 저장 → 갱신 누락 시 모순
  - 여러 화면의 Store가 같은 데이터를 각자 보유
- 처방: 복사본을 지우고 Store를 직접 읽기, 파생값은 계산 프로퍼티로

### 동작 방식

```
① View          send(.refreshTapped)
② reduce        state.isLoading = true, return .fetchList    ← 상태를 바꾸는 유일한 곳
③ Effect        Store가 실행 (API 호출)
④ 결과 재입력    send(.listResponse(result))                 ← 결과도 새 Intent로 입구 통과
⑤ reduce        state.items = …, isLoading = false
⑥ View          state를 관찰하다 다시 렌더링
```

- **Intent는 값일 뿐**. "새로고침 탭됨"이라는 사실만 담고 상태를 바꾸지 않음
- **reduce는 순수 함수** `(State, Intent) → (새 State, Effect)`
  - API 호출 같은 부수효과를 직접 실행하지 않고 "할 일"만 반환
  - 값끼리 비교하는 단위 테스트 가능
  - 이름의 유래: 현재 상태 = `intents.reduce(initialState, reduce)`. Intent 시퀀스를 접은 결과
- **Effect는 상태를 직접 건드리지 않음**. 결과를 Intent로 다시 보냄
  - Effect에서 바로 `state.items = items`를 넣으면 결국 MVVM · MVC처럼 여러 곳에서 상태를 변경하게 됨
- View와의 연결은 두 갈래: **state 읽기**(`private(set)`) + **send 쓰기**

### 대안과 트레이드오프

비교 대상: **화면 상태가 흩어지고 변경 경로를 추적하기 어려운 문제의 해법** / 판단 기준: 변경 입구의 수, 코드량, 강제력

| 방법 | 얻는 것 | 잃는 것 |
| --- | --- | --- |
| **MVI** | 변경 입구 하나, 순수 reduce 테스트, Intent 로그 재현 | Intent · reduce · Effect 보일러플레이트 |
| SwiftUI 기본 흐름 (`@State` · `@Observable` + `Binding`) | 프레임워크 내장, 코드 최소, 프로퍼티 단위 무효화 | `Binding`을 받은 누구나 값을 씀 → 변경 경로 분산, 추적 · 재현 · 전이 테스트 어려움 |
| MVVM + 단일 State struct | SSOT를 적은 코드로, 팀에 익숙 | 변경 입구 = 메서드 수. 복잡한 화면일수록 어디서 변경되는지 찾기 어려움 |
| MVVM + Input/Output (Rx · Combine) | 입력 → 출력 스트림 변환이 명시적 | 상태가 여러 Output에 나뉘어 SSOT 약함, Rx 학습 비용 |
| [[TCA (The Composable Architecture)]] | MVI를 라이브러리로 강제. 리듀서 합성(`Scope`), 의존성 주입, `TestStore` | 학습 곡선, 외부 의존, 걷어내기 어려움 |

같은 '즐겨찾기 토글'의 코드량 차이

```swift
// SwiftUI 기본 흐름 — 1줄
Toggle("즐겨찾기", isOn: $model.isFavorite)

// MVI — 3곳
Toggle("즐겨찾기", isOn: Binding(
    get: { store.state.isFavorite },
    set: { store.send(.favoriteToggled($0)) }))
// + Intent case + reduce 분기
```

**MVVM + 단일 State → MVI로 옮길 신호**

- 화면이 복잡해져 어디에서 상태가 변경되는지 찾기 어려움
- 재현이 어려운 상태 버그가 반복됨
- 여러 메서드가 같은 필드(`isLoading` · `error`)를 각자 세팅
- 연타 · 늦은 응답으로 인한 비동기 경합 버그
- 사용자 · 푸시 · 소켓 · 타이머 등 입력원이 여럿
- 메서드 안에 async가 섞여 상태 전이 테스트가 어려움

### 언제 쓰면 안 되는가

- **단순한 화면**: 토글 하나에도 Intent case · reduce 분기 · 테스트 → 보일러플레이트가 이득보다 큼
- **고빈도 입력** (키 입력 · 드래그 · 스크롤 오프셋 · 애니메이션)
  - 입력마다 Intent → reduce → State 교체 → 관찰 뷰 재평가
  - [[ObservableObject]] 방식이면 State 어느 필드가 바뀌어도 구독 뷰 전부 무효화
  - View 로컬 [[@State]] · `@FocusState`에 두고 확정 시점에만 send
- **일회성 이벤트** (토스트 · 화면 이동 · 햅틱)
  - 상태가 아니라 사건. State에 둘지 자체가 논쟁거리
  - `showToast: Bool`로 두면 이전 값이 남아 보이지 않아야 할 때 다시 보일 수 있음 → 소비 후 리셋 필요
- **거대한 단일 State**: State · Intent · reduce가 함께 비대해짐 (God reducer) → 하위 기능으로 쪼개 합성 (TCA `Scope`)
- **Effect 경합**: 연타 시 요청 중복, 늦게 도착한 옛 응답이 최신 상태를 덮음
  - 변경 경로가 하나라고 경합이 막히지는 않음
  - 취소 ID · 요청 식별자 필요
- **여러 화면이 같은 데이터를 공유**: 화면마다 State에 복사하면 원본이 여럿 → 아래 "공유 상태" 참고

### 실전 적용

**SwiftUI 구현 골격**

```swift
@MainActor @Observable
final class ListStore {
    struct State { var items: [Item] = []; var isLoading = false; var error: String? }
    enum Intent { case refreshTapped; case listResponse(Result<[Item], any Error>) }
    enum Effect { case fetchList }

    private(set) var state = State()           // 읽기 전용 노출

    func send(_ intent: Intent) {              // 유일한 입구
        if let effect = Self.reduce(&state, intent) { run(effect) }
    }

    static func reduce(_ state: inout State, _ intent: Intent) -> Effect? {   // 순수 함수
        switch intent {
        case .refreshTapped:
            state.isLoading = true; return .fetchList
        case .listResponse(.success(let items)):
            state.isLoading = false; state.items = items; return nil
        case .listResponse(.failure(let error)):
            state.isLoading = false; state.error = "\(error)"; return nil
        }
    }

    private func run(_ effect: Effect) {       // 부수효과는 여기서만
        switch effect {
        case .fetchList:
            Task {
                do { send(.listResponse(.success(try await api.fetch()))) }
                catch { send(.listResponse(.failure(error))) }
            }
        }
    }
}
```

**선언형 UI와 잘 맞는 이유**

- 선언형 UI는 "상태 → 화면", MVI는 "의도 → 상태". 두 방향이 맞물려 고리가 끊김 없이 닫힘 ([[선언형 UI (Declarative UI)]])
- UIKit은 개발자가 UI를 직접 갱신
  - MVI가 매번 State 전체를 내놓으면, 이전 값과 비교(diff)해 바뀐 곳만 고치는 코드를 직접 작성해야 함
  - `UITextField.text` · `UISwitch.isOn`처럼 위젯이 자기 값을 들고 있음 → 두 번째 원본
- SwiftUI는 시스템이 내부적으로 갱신. State 전체를 넘겨도 필요한 곳만 갱신 ([[뷰 업데이트 사이클 (View Update Cycle)]], [[Diffing]])
- SwiftUI 자체가 뷰 하나 안에서 "상호작용 → Action → State 변경 → View 갱신"으로 도는 작은 MVI 고리 (WWDC19 "Data Flow Through SwiftUI")
- 마찰: `TextField` · `Toggle` · `.sheet(isPresented:)`의 양방향 `Binding` → `Binding(get:set:)`으로 send에 연결하는 보일러플레이트

**관찰 단위 문제: `var state` 한 덩어리**

- `@Observable` Store에 `var state: State`(struct)를 두면 관찰 단위가 `state` 프로퍼티 하나
  - State는 일반 struct라 안의 필드는 추적 대상이 아님
  - 필드 하나를 바꿔도 struct 전체를 `state`에 다시 쓰는 것 → `\.state`를 읽은 뷰 전부 무효화

| 해법 | 얻는 것 | 잃는 것 |
| --- | --- | --- |
| Store에 프로퍼티를 펼침 | 필드 단위 무효화, 코드 최소 | State 값과 순수 reduce가 사라짐 → MVVM에 가까워짐 |
| `@ObservationIgnored` 원본 `state` + 관찰용 사본 프로퍼티 | 순수 reduce 유지 + 필드 단위 무효화 | 필드마다 선언 · 동기화 줄. 빠뜨리면 반영 누락 |
| TCA `@ObservableState` | 관찰 장치를 매크로가 State struct 안에 자동 생성. 사본 없음 | 외부 의존 |
| Store는 화면 꼭대기에서만 읽고 하위 뷰엔 값만 전달 | 하위 뷰 입력이 같으면 body 건너뜀 (Compose 방식) | 부모 body는 매번 재평가 |
| UI 로컬 상태는 Store 밖 (`@FocusState` · `@State`) | 애초에 Store 변경이 아님 | 다른 화면 · 로직이 그 값을 알아야 하면 불가 |

- 디버깅: body 안에 `let _ = Self._printChanges()` (언더스코어 비공개 API, 디버깅 전용)

> SwiftUI의 기본 뷰 비교는 리플렉션 기반 내부 비교라 규칙이 공개되지 않았다([[Diffing]]). 하위 뷰가 확실히 건너뛰어지게 하려면 `Equatable` + `.equatable()` ([[EquatableView]])

**TCA `@ObservableState` 내부 (1.26.2 소스 기준)**

- 매크로가 각 저장 프로퍼티를 접근자로 바꿈
  - `get`: `_$observationRegistrar.access(self, keyPath: \.count)` → 읽음 기록
  - `set`: `mutate(…)` → Equatable이면 `!=`일 때만 알림. 같은 값은 조용히 대입
  - 실제 값은 `_count`에 저장
- State struct가 `Observable`을 직접 채택
- struct인데 관찰이 되는 이유: Apple `ObservationRegistrar`가 내부에 `final class Extent`를 보유 → 복사본끼리 관찰자 목록 공유
- `_$id`(UUID): 필드만 바뀐 것과 State 통째 교체를 구분. Store는 루트 `_$id`가 바뀔 때만 `\.currentState` 알림
- 매크로 파일은 Apple `@Observable` 매크로 구현 기반 (Apple 저작권 표기 유지). class · actor에는 적용 불가

> 중첩된 자식 State를 제자리 수정할 때 `_$willModify()`로 새 UUID를 받는 것은 코드로 확인했다. 목적(수정 전 복사본을 다시 대입하면 변경으로 감지)은 추정이다.

**Android Compose는 어떻게 푸나**

- 전략이 반대
  - TCA: 관찰 쪽에서 무효화 자체를 필드 단위로 좁힘
  - Compose: 그리는 쪽에서 넓게 무효화한 뒤, 하위 전파를 인자 비교로 끊음
- StateFlow는 `equals`로 같은 값을 방출하지 않음 (TCA `shouldNotifyObservers`와 같은 역할)
- 컴파일러가 모든 composable에 "인자가 이전과 같으면 건너뛰기" 코드를 생성
  - stable 타입은 `equals`, unstable 타입은 `===` (Strong skipping, Kotlin 2.0.20부터 기본)
  - data class `copy()`는 얕은 복사 → 안 바뀐 필드는 같은 참조 → 건너뛰기 성립
- 고빈도 값은 읽기 지연(람다 modifier) · `derivedStateOf` · 로컬 `remember`
- Google UI layer 가이드: UiState 필드가 많을수록 방출이 잦아짐 → 필요하면 스트림 분리 허용

**공유 상태: 여러 화면이 같은 데이터를 쓸 때**

- 화면 하나 기준이면 장바구니 목록 `[CartItem]`의 원본은 State struct
- 탭바 배지 · 결제 화면도 같은 목록을 쓰면 원본을 화면 밖으로 옮김

| 방법 | 얻는 것 | 잃는 것 |
| --- | --- | --- |
| 상위 State로 끌어올림 (Redux · TCA) | 모든 변경이 reduce 하나, MVI 순수성 유지 | 루트 비대, 화면이 상위 Intent 타입을 알아야 함 (TCA `Scope` · `@Shared`로 완화) |
| 공유 저장소(Repository)를 원본으로 | 화면끼리 독립, 도메인 데이터는 데이터 레이어가 소유 | 일부 데이터가 State 밖 → 순수성 깨짐. 그 부분은 저장소를 대역으로 테스트 |

- 서버 · DB에 저장되는 도메인 데이터면 공유 저장소 쪽이 자연스러움 (Android 아키텍처 가이드도 데이터 레이어를 SSOT로 둠)

### 기반 개념

- [[단방향 데이터 흐름 (Unidirectional Data Flow)]] — MVI가 구현하는 원칙
- 반응형 프로그래밍 — 원형 MVI(Cycle.js · Android)는 Rx 스트림 위. SwiftUI에선 [[Observation]]과 선언형 렌더링이 그 역할
- [[선언형 UI (Declarative UI)]] — `View = f(State)`. 상태만 바꾸면 화면이 따라옴
- 순수 함수 — reduce가 부수효과 없이 `(State, Intent) → State`로 동작하는 전제
- [[값 의미론 (Value Semantics)]] — State struct가 복사되어 이전 · 다음 상태가 독립. 비교 · 테스트 가능

### 더 파볼 질문

- UIKit 위젯이 자기 값을 들고 있다는 점이 MVI에서 구체적으로 어떤 동기화 비용을 만드는가
- Effect 경합(연타 · 늦은 응답)을 MVI 구조 안에서 어떻게 취소 · 무시하는가
- 일회성 이벤트를 State 대신 별도 스트림으로 둘 때의 트레이드오프
- 레지스트라가 접근을 기록하고 알림을 보내는 방식 ([[Observation]], withObservationTracking)

### 관련

- [[DataFlow]] — SwiftUI의 아키텍처 선택지 비교
- [[선언형 UI (Declarative UI)]]
- [[뷰 업데이트 사이클 (View Update Cycle)]]
- [[Diffing]]
- [[EquatableView]]
- [[@State]]
- [[ObservableObject]]
- [[TCA (The Composable Architecture)]]
- [[Architecture]]

### 출처

- André Staltz, Cycle.js — [Model-View-Intent](https://cycle.js.org/model-view-intent.html)
- Hannes Dorfmann, "Reactive Apps with Model-View-Intent" (2017)
- Redux — [Three Principles](https://redux.js.org/understanding/thinking-in-redux/three-principles), [Fundamentals Part 2](https://redux.js.org/tutorials/fundamentals/part-2-concepts-data-flow)
- [The Elm Architecture](https://guide.elm-lang.org/architecture/)
- WWDC19 "Data Flow Through SwiftUI", WWDC20 "Data Essentials in SwiftUI", WWDC23 "Discover Observation in SwiftUI"
- [SE-0395 Observation](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0395-observability.md)
- TCA 1.26.2 소스 — [ObservableStateMacro.swift](https://github.com/pointfreeco/swift-composable-architecture/blob/1.26.2/Sources/ComposableArchitectureMacros/ObservableStateMacro.swift), [ObservationStateRegistrar.swift](https://github.com/pointfreeco/swift-composable-architecture/blob/1.26.2/Sources/ComposableArchitecture/Observation/ObservationStateRegistrar.swift), [Store.swift](https://github.com/pointfreeco/swift-composable-architecture/blob/1.26.2/Sources/ComposableArchitecture/Store.swift#L389-L408)
- Swift 표준 라이브러리 — [ObservationRegistrar.swift](https://github.com/swiftlang/swift/blob/main/stdlib/public/Observation/Sources/Observation/ObservationRegistrar.swift)
- TCA 문서 — Performance, Sharing state, Migrating to 1.7
- Android Developers — [UI layer](https://developer.android.com/topic/architecture/ui-layer), [Guide to app architecture](https://developer.android.com/topic/architecture), [Stability in Compose](https://developer.android.com/develop/ui/compose/performance/stability), [Strong skipping mode](https://developer.android.com/develop/ui/compose/performance/stability/strongskipping), "ViewModel: One-off event antipatterns" (2022)
- kotlinx.coroutines — [StateFlow](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-state-flow/)
