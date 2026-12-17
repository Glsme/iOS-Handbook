# 존재 타입 (Existential Type)
"P를 준수하는 타입이라면 무엇이든 담을 수 있는 **하나의 타입**". 표기는 `any P` (SE-0335, Swift 5.6).
[[제네릭 (Generics)]]이 타입을 모른 채 **코드**를 쓰게 한다면, 존재 타입은 타입을 모른 채 **값**을 담게 한다. `some`과의 대비는 [[Opaque Type]].

### 왜 필요한가
변수·프로퍼티·배열 원소는 컴파일 시점에 타입 하나와 크기 하나가 정해져야 한다. 그런데 구체 타입을 하나로 적을 수 없는 자리가 있다.

- 구체 타입을 하나로 적을 수 없는 자리 셋
  - 섞어 담기: `[any Animal] = [Dog(), Cat()]`
  - 바꿔 끼우기: `var p: any Animal = Dog()` 뒤 `p = Cat()`
  - 실행 중 선택: `Bool.random() ? Dog() : Cat()`
- 제네릭으로는 불가. `T`는 호출부가 컴파일 시점에 **하나** 채우는 칸
  - `var q: some Animal = Dog()` 뒤 `q = Cat()` → `cannot assign value of type 'Cat' to type 'some Animal'`
- **존재 타입은 타입의 유연성을 위해 존재한다.** 여러 구체 타입을 겉보기에 타입 하나로 묶고, 타입 검사는 컴파일 시점에 유지
- 없을 때 남는 선택지: `Any` + 캐스팅(컴파일 시점 검사 상실), enum(닫힌 집합), 공통 상위 클래스(값 타입 불가)

#### 개념과 표기는 별개의 사건

| 사건 | 시점 | 한 일 |
| --- | --- | --- |
| 존재 타입(개념) | Swift 초기 | `let x: Animal` — 프로토콜 이름을 타입 자리에 그대로 |
| `any` 표기 | SE-0335, Swift 5.6 | 존재 타입을 숨기지 않고 코드에 드러냄. 새 능력 없음 |
| associatedtype·`Self` 프로토콜 허용 | SE-0309, Swift 5.7 | 금지 단위를 프로토콜 전체 → 멤버 하나하나로 |

- `any`로 드러내는 이유
  - 비용(박싱, 동적 디스패치)이 표기에 보이지 않았음
  - 제약 `<T: Animal>`과 타입 `Animal`의 겉모습이 같아 제네릭과 혼동
- `any`를 붙이는 기준 = 프로토콜을 **타입 자리**에 쓸 때. associatedtype 유무와 무관
  - 붙임: 변수·프로퍼티·파라미터·배열 원소의 타입
  - 안 붙임: 제약(`<T: P>`, `some P`), 채택 선언(`struct Dog: Animal`)
- 강제는 아직 기본이 아님 (Swift 6.4 실측)
  - `let a: Animal`: Swift 6 언어 모드에서도 진단 없음
  - `let c: Container`(associatedtype 있음): 경고
  - `ExistentialAny` 플래그를 켜면 `let a: Animal`도 경고 (`will be an error in a future Swift language mode`)
  - 차이의 이유 = 옛 코드 호환. associatedtype·`Self` 프로토콜은 5.7 전에 타입 자리에 쓸 수 없어 깨질 코드가 없음 → 처음부터 요구
- associatedtype·`Self`는 프로토콜 **안에** 처음부터 쓸 수 있었음 ([[Equatable]], `Collection`, [[View]])
  - 막혔던 것은 그런 프로토콜을 **타입 자리에 쓰는 것**뿐: `Protocol can only be used as a generic constraint because it has 'Self' or associated type requirements`

### 내부 동작

#### 상자 5워드
`any Animal` 변수의 실물은 **existential 컨테이너**다. 무엇을 담든 겉 크기가 같다.

```
word0~2  값 버퍼 (3워드)
word3    타입 메타데이터 포인터
word4    protocol witness table 포인터
```

- 실측: word3 = `type metadata for Dog`, word4 = `protocol witness table for Dog : Animal`
- VWT(Value Witness Table)는 상자에 없음. 타입 메타데이터의 한 칸 앞(`metadata[-1]`)
  - WWDC16의 "값 버퍼 + VWT + PWT" 그림은 이를 단순화한 모델
- 두 표의 구분
  - VWT: 값을 **다루는** 법 — 복사·이동·파괴, 크기·정렬
  - PWT: 값에게 **시키는** 법 — 프로토콜 요구사항의 구현 주소록
- `pet.eat()`: 상자의 PWT → `eat` 칸 → `Dog.eat`
- `let b = pet`: 상자의 타입 메타데이터 → VWT → 복사 함수. 복사하는 코드는 속이 `Dog`인지 모름
- PWT는 프로토콜마다 하나 → 상자 크기가 달라짐 (실측)

| 타입 | 크기(바이트) | 구성 |
| --- | --- | --- |
| `any Animal` | 40 | 값 버퍼 3 + 타입 메타데이터 1 + PWT 1 |
| `any Animal & CustomStringConvertible` | 48 | PWT 2 |
| `Any` | 32 | PWT 없음 |
| class 전용 프로토콜 | 16 | 참조 1 + PWT 1. 값 버퍼·메타데이터 불필요 |
| `any Error` | 8 | 포인터 하나 |

#### 인라인과 힙 박스
값 버퍼에 직접 담기는 조건은 셋이다. 하나라도 어기면 힙 박스에 두고 word0에 박스 주소만 담는다.

1. 크기 3워드(24바이트) 이하
2. 정렬 8바이트 이하
3. 비트 복사로 옮길 수 있는 값

| 담은 struct | 크기 / 정렬 | 결과 (실측) |
| --- | --- | --- |
| Int 3개 | 24 / 8 | 인라인. word0~2 = 1, 2, 3 |
| Int 4개 | 32 / 8 | 힙. 박스+16에 1, 2, 3, 4 |
| `SIMD2<Double>` 하나 | 16 / 16 | 힙 (정렬 초과) |
| 강한 참조 하나 | 8 / 8 | 인라인. word0 = 객체 주소 |
| `weak` 참조 하나 | 8 / 8 | 힙 (비트 복사로 옮길 수 없음) |

- 정렬(alignment) = 값이 놓일 수 있는 주소의 배수. `MemoryLayout<T>.alignment`
- `weak`를 가진 struct **자체**는 힙에 가지 않음. 그냥 변수일 때는 스택, `any P`에 담을 때만 박스 ([[weak]])
  - 감싸는 함수의 IR에 `swift_allocObject` 호출이 생김. 강한 참조 struct와 Int 3개 struct에는 없음
- 힙 박스는 복사 시점에 공유, 수정 시점에 복사
  - `var b = pet` 직후: 두 상자의 word0이 같은 주소, 참조 카운트만 증가
  - `b`를 수정한 뒤: `b`만 새 박스. `pet`의 값은 그대로

> 1·2번 조건은 ABI 문서에 명시돼 있다. 3번 조건과 박스 공유는 VWT 플래그와 주소를 읽은 실측이고, 공개 문서에 없는 런타임 구현 세부다. `weak`가 3번에 걸리는 이유는 확인하지 못했다(Objective-C의 weak 참조가 변수 주소를 런타임에 등록하는 것과 관련된 것으로 추정).

#### 타입 검사는 컴파일 시점
런타임으로 미뤄지는 것은 **저장 방식과 실행할 구현**뿐이다.

- 프로토콜에 없는 멤버: `pets[0].bark()` → 컴파일 에러 `value of type 'any Animal' has no member 'bark'`
- 런타임 실패는 직접 쓴 강제 캐스팅뿐: `pets[1] as! Dog` → `Could not cast value of type 'Cat' to 'Dog'`. `as?`는 `nil`

### 대안과 트레이드오프
비교 대상: "서로 다른 타입의 값을 하나의 타입으로 담아 다룬다"는 문제의 해법 / 판단 기준: 유연성(섞기·교체·열린 집합), 속도, 타입 정보 보존

| 대안 | 얻는 것 | 잃는 것 |
| --- | --- | --- |
| **`any P`** | 섞어 담기, 실행 중 교체, 열린 집합 | 박싱, 동적 디스패치, 특수화 불가, 타입 정보(associatedtype이 `Any`로, `==` 불가) |
| 제네릭 `<T: P>` · `some P` | 속도(박싱 없음, 정적 디스패치, 특수화), 타입 정보 보존 | 섞어 담기·교체 불가, 제네릭 전염 |
| enum | 정적, 힙 없음, 빠뜨린 `switch`를 컴파일러가 잡음 | 확장에 닫힘 |
| 공통 상위 클래스 | 섞어 담기, 저장 프로퍼티 공유 | class 전용, 단일 상속이라 계층이 깊어짐 |
| 손으로 만든 타입 소거 래퍼 (`AnySequence`, `AnyPublisher`) | associatedtype을 유지한 채 구체 타입만 숨김, 래퍼가 프로토콜을 준수 | 보일러플레이트, 간접 호출·할당은 그대로 |
| 클로저 저장 | 프로토콜 없이 동작만 주입 | 동작이 여럿이면 번거로움, 캡처 비용 |

- **타입 안전은 `any`와 제네릭 둘 다 컴파일 시점에 지킨다.** 준수하지 않는 값 주입, 프로토콜에 없는 멤버 호출 모두 양쪽에서 컴파일 에러
- 갈리는 것은 안전성이 아니라 **유연성 ↔ 속도·타입 정보**
- enum과 `any`의 선택
  - 종류가 스펙으로 고정: enum. 종류가 추가되면 어차피 코드를 고쳐야 하므로 case 추가가 나음
  - 다른 모듈이 종류를 추가해야 함: `any`
- associatedtype·`Self` 프로토콜을 타입 자리에 쓸 수 없던 시절(~5.6)의 해법 = 제네릭으로 끌어올리기, 타입 소거 래퍼 ([[타입 소거 (Type Erasure)]])

### 언제 쓰면 안 되는가

#### 컴파일 에러가 나는 사용
판별법: **속에 다른 타입이 들었다고 상상해도 말이 되는가.**

| 코드 | 결과 | 이유 |
| --- | --- | --- |
| `pets[0].eat()` | 통과 | 속이 무엇이든 `eat`은 있음 |
| `pets[0].bark()` | 에러 | 속이 `Cat`이라면 `bark` 없음 |
| `a == b` (`any Equatable` 둘) | 에러 | 속 타입이 같다는 보장 없음 |
| `c.add(1)` (`Item`을 받음) | 에러 | 속이 `StringBox`라면 `Int`를 못 받음 |
| `c.first` (`Item?`을 돌려줌) | 통과, 타입은 `Any?` | 무엇이 나오든 `Any`로 받으면 됨 |
| `feedAll<T: Animal>(_: [T])`에 `[any Animal]` | 에러 | `any Animal`은 Animal을 담는 타입이지 준수하는 타입이 아님 |

- **받는 것은 안전, 주는 것이 위험.** SE-0309가 멤버를 가르는 기준
  - first는 값을 가져오는 것이라 어떤 타입이든 상관없음
  - add는 값을 넣는 것이라 속 타입과 다르면 사고
- `==`: 요구사항이 `static func == (lhs: Self, rhs: Self)`
  - 컴파일러는 Equatable이라는 정보만 갖고 구체 타입은 모름 → 속 타입이 실제로 같아도(`1`과 `2`) 에러
  - 비교하려면: `as?`로 상자를 열기, 또는 `func same<T: Equatable>(_ l: T, _ r: T)`로 "둘은 같은 타입"을 선언
- 값 하나를 제네릭에 넘기는 것은 통과: `feed(pets[0])` — 상자를 열어 속 타입을 `T`로 넘김 (SE-0352)

#### 컴파일은 되지만 피할 자리
- 타입이 컴파일 시점에 하나로 정해지는 자리의 습관적 `any` — 유연성은 쓰지 않으면서 박싱·동적 디스패치·특수화 불가만 부담
- 뜨거운 루프 안의 계산 코드
- 제네릭으로 풀 수 있으면 제네릭. WWDC22 권장: 기본은 `some`, 저장할 유연성이 필요할 때 `any`

### 실전 적용
- **의존성 주입**: `let repository: any UserRepository`
  - 무엇을 넣을지 주입하는 쪽이 실행 시점에 정함 (앱에서는 실제 구현, 테스트에서는 가짜)
  - `some`은 불가. 구현부가 컴파일 시점에 하나로 정하는 타입 → `property declares an opaque return type, but has no initializer expression`
  - `ViewModel<R: UserRepository>`는 가능하지만 `ViewModel<RealRepo>` ≠ `ViewModel<MockRepo>`
    - 교체 대입: `cannot convert value of type 'MockRepo' to expected argument type 'RealRepo'`
    - 전염: ViewModel을 받는 곳마다 `R`을 적어야 함 (`reference to generic type requires arguments in <...>`)
  - 저장소 호출은 I/O라 동적 디스패치 비용이 묻힘 → 이 자리의 기본은 `any`
- **delegate**: `weak var delegate: (any UITableViewDelegate)?` — 프레임워크는 앱보다 먼저 컴파일되어 delegate의 타입을 알 수 없고, 실행 중 교체 가능
- **`throws`**: 에러 타입을 적지 않은 `throws` = `throws(any Error)`. 경로마다 다른 에러 타입을 던질 수 있음
- **이종 컬렉션**: `[any Animal]`

### 기반 개념

| 기반 | 역할 | 빼면 |
| --- | --- | --- |
| [[Protocol]] (계약) | 부를 수 있는 멤버를 컴파일 시점에 한정 | `Any`처럼 캐스팅 없이는 아무것도 못 부름 |
| [[witness table]] (PWT) | 요구사항의 구현 주소록 | 프로토콜의 메서드를 구현에 연결하지 못함 |
| [[타입 메타데이터 (Type Metadata)]] + VWT | 속 타입의 정체, 크기·정렬, 복사·파괴 방법 | 상자 복사·해제 불가, `as?`·`type(of:)` 불가 |
| 값 버퍼 + 힙 박싱 | 크기가 제각각인 값을 고정 크기 상자에 담기 | 변수·배열 원소의 크기를 정할 수 없음 |

- 재료는 제네릭의 숨은 인자 둘과 같음. 제네릭은 인자로 따로 받고, `any`는 값과 함께 상자에 실음 ([[메서드 디스패치 (Method Dispatch)]]의 배달 방식)

### 더 파볼 질문
- 받기는 안전하고 주기가 위험한 이유를 `c.first`·`c.add(1)`로 자료 없이 설명할 수 있는가 — 재인출에서 가장 늦게 통과한 지점
- 제네릭이 `any`보다 얻는 것을 "안전성"이 아닌 말로 설명할 수 있는가
- VWT와 PWT의 구분을 자기 말로 설명할 수 있는가
- 존재 이유 셋 중 실행 중 교체·실행 중 선택의 예를 들 수 있는가
- `weak` 참조가 비트 복사로 옮길 수 없는 값으로 분류되는 이유 (미확인)
- 상자를 여는 일(SE-0352)은 어떤 조건에서 일어나고 어디서 막히는가
- `any Collection<Int>`(SE-0353)는 associatedtype이 `Any`로 지워지는 문제를 어디까지 푸는가
- `any Error`가 8바이트인 이유

### 관련
- [[제네릭 (Generics)]] — 반대편. 호출부가 컴파일 시점에 하나 채우는 칸
- [[Opaque Type]] — `some`과의 대비
- [[메서드 디스패치 (Method Dispatch)]] — PWT 경유 호출, 표의 배달 방식
- [[프로토콜 지향 프로그래밍 (POP)]] — 프로토콜로 추상화하는 쪽의 큰 그림
- [[struct가 상속을 지원하지 않는 이유]] — 저장 축과 디스패치 축
- [[Equatable]] — `Self` 요구사항의 단골 예

### 출처
- [Swift Book — Opaque and Boxed Protocol Types](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/opaquetypes/)
- [SE-0335 Introduce existential any](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0335-existential-any.md) · [SE-0309 Unlock existentials for all protocols](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0309-unlock-existential-types-for-all-protocols.md) · [SE-0352 Implicitly Opened Existentials](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0352-implicit-open-existentials.md) · [SE-0353 Constrained Existential Types](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0353-constrained-existential-types.md) · [SE-0413 Typed throws](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0413-typed-throws.md)
- Swift ABI — [Type Layout](https://github.com/swiftlang/swift/blob/main/docs/ABI/TypeLayout.rst) (Existential Container Layout) · [Type Metadata](https://github.com/swiftlang/swift/blob/main/docs/ABI/TypeMetadata.rst)
- WWDC 2016 [Understanding Swift Performance](https://developer.apple.com/videos/play/wwdc2016/416/) (existential 컨테이너)
- WWDC 2022 [Embrace Swift generics](https://developer.apple.com/videos/play/wwdc2022/110352/) · [Design protocol interfaces in Swift](https://developer.apple.com/videos/play/wwdc2022/110353/)
- 실측: Swift 6.4 (`MemoryLayout`, 상자 메모리 덤프와 심볼 확인, VWT 플래그, `swiftc -emit-ir`, `-typecheck` 진단)
