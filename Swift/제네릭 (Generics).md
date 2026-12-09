# 제네릭 (Generics)
타입을 매개변수로 받아, 코드 한 벌을 여러 타입에 타입 안전하게 재사용하는 기능. `func f<T>(_:)`, `struct Stack<Element>`.
[[Protocol]] 제약(`<T: P>`)과 짝을 이루고, `some`·`any`와의 관계는 [[Opaque Type]]으로 이어진다.

> 이 노트는 학습 세션 중단 시점의 초안이다. `(미정리)` 표시는 재인출 검증을 통과하지 못한 부분.

### 왜 필요한가
- 타입별 복붙(`IntStack`, `StringStack`): 타입이 늘 때마다 보일러플레이트 증가, 수정 시 N곳
- `Any` 한 벌: 보일러플레이트는 없지만 **타입 안전성 상실**
  - `push("10")`은 그대로 통과, `pop()` 후 `as! Int`에서 런타임 크래시 — 원인과 먼 곳에서 터짐
  - `as?`로 꺼내면 크래시 없이 조용히 `nil`
- **제네릭 = 재사용 + 타입 안전성을 동시에.** 컴파일 시점에 타입이 결정되어, 같은 실수가 컴파일 에러로 드러난다.
- 하나인 것은 **정의(설계도)**. `Stack<Int>`와 `Stack<String>`은 서로 다른 타입이라 대입 불가

### 내부 동작

#### 누가·언제 정하나 (미정리)
타입 파라미터는 값 파라미터와 같은 규칙을 따른다. **파라미터는 호출자가, 반환값은 구현이 채운다.**

| | 값의 세계 | 타입의 세계 |
| --- | --- | --- |
| 파라미터 | `square(3)`의 `3` — 호출자, 런타임 | `<T>` · 파라미터 `some` — 호출자, 컴파일 시점 |
| 반환 | `seven()`의 `7` — 구현 | 반환 `some` — 구현, 컴파일 시점 |

- 컴파일러는 결정자가 아니라 **인자를 읽어 T 칸을 대신 적고(추론), 제약을 검사하는 쪽**
- 파라미터 `some Animal` = `<T: Animal>`의 축약(SE-0341). 실측 SIL 시그니처가 같음
  - `feedG<T: Animal>` → `<T where T : Animal> (T) -> Int`
  - `feedS(_: some Animal)` → `<τ_0_0 where τ_0_0 : Animal> (τ_0_0) -> Int`
- 반환 `some`은 결정권이 뒤집힘. **정하는 쪽은 알고, 반대쪽 코드는 모름. 컴파일러는 양쪽 다 앎.**

| | 정하는 쪽 | 모르는 쪽(코드) | 컴파일러 |
| --- | --- | --- | --- |
| 파라미터 `some` | 호출자 | 함수 본문 | 앎 |
| 반환 `some` | 구현부 | 호출자 | 앎 |

- 반환 `some` 실측: 호출부에서 `a.bark()` → `value of type 'some Animal' has no member 'bark'`, 같은 코드의 `a.eat()`은 `-O`에서 `return 1`로 통째로 펼쳐짐 (컴파일러는 Dog임을 앎)
- `any Animal` 파라미터: 꺾쇠 없는 일반 함수. 파라미터 타입은 `any Animal` 하나로 고정, **상자 속 내용물은 호출자가 넘긴 값**이 실행 중에 정함

#### 실행 코드: 범용 한 벌 + 숨은 인자 (미정리)
기본 상태의 제네릭 함수는 **본문 한 벌**이다. 타입마다 복사하지 않는다(C++ 템플릿과 다른 점).

```
// 우리가 쓴 코드
func contains<T: Equatable>(_ items: [T], _ x: T) -> Bool

// 컴파일러가 만드는 함수 (개념 모델)
contains(items, x, T: 타입 메타데이터, T_Equatable: witness table)

// Debug IR 호출부 실측 — 같은 함수, 마지막 두 인자(카드)만 다름
call contains<A>(배열, 2,   type metadata for Int,    protocol witness table for Int)
call contains<A>(배열, "a", type metadata for String, protocol witness table for String)
```

- 타입 메타데이터: T의 크기·정렬·복사·해제 방법 → 모르는 T를 복사·해제할 수 있는 근거
- protocol witness table: 제약이 약속한 메서드의 주소록 → 본문의 `==`가 Int의 `==`에 도착하는 경로
- **주소는 본문 안이 아니라 호출할 때마다 바깥에서 들어온다.** 본문이 하나인데 Int의 주소를 박아 두면 String 호출도 Int의 `==`를 부르게 되기 때문이다.
- 카드는 힙이 아님. 바이너리 읽기 전용 데이터 영역의 표를 가리키는 포인터 ([[메서드 디스패치 (Method Dispatch)]])

#### 특수화 (미정리)
- **특수화** = 본문 복제, 타입 전용 사본 생성 → 카드 인자 사라짐, 정적 호출
- **인라인** = 호출 자리에 본문을 붙여 넣기
- 별개 단계, 특수화가 먼저. `@inline(never)` 실측에서 Int·String 사본(`Si_Tg5`, `SS_Tg5`)은 생기고 인라인은 안 됨
- 특수화는 기반이 아니라 성능 보너스. 없어도 동작은 같음

특수화의 세 관문 — 모두 통과해야 일어난다.

| 관문 | 통과 | 불통과 |
| --- | --- | --- |
| 최적화 레벨 | `-O`, `-Osize` (Release) | `-Onone` (Debug) |
| 호출 줄에서 구체 타입이 보임 | `contains(ints, 2)` | `any P`에서 꺼낸 값, 특수화 안 된 바깥 제네릭 |
| 본문이 보임 | 같은 파일, 같은 모듈 + WMO, 다른 모듈 + `@inlinable` | 파일 단위 컴파일의 다른 파일, 다른 모듈(`@inlinable` 없음) |

- 실측(Swift 6.4): SPM 같은 별도 모듈의 `public` 제네릭은 `@inlinable`이 없으면 앱 쪽에서 범용 `plainContains<A>` 호출, 있으면 앱 쪽에 `generic specialization <Int>` 생성 (library evolution 여부 무관)
- Xcode 기본값: Debug = Incremental + `-Onone`, Release = Whole Module + `-O` → Debug 속도로 제네릭 비용 판단 금지
- `@inlinable`의 대가: 본문이 공개 인터페이스의 일부가 됨, internal 참조에 `@usableFromInline` 필요, 본문 변경 시 클라이언트 재컴파일 필요

> 관문을 다 통과해도 재귀로 타입이 끝없이 커지는 경우 등은 옵티마이저 휴리스틱이 제한한다. 컴파일러 구현 세부라 공개 문서로 확인하지 못했다.

### 대안과 트레이드오프
비교 대상: "타입마다 같은 코드를 다시 써야 하는 문제"의 해법 / 판단 기준: 재사용, 타입 안전성, 성능, 섞어 담기

| 대안 | 얻는 것 | 잃는 것 |
| --- | --- | --- |
| 타입별 복붙 | 타입 안전, 최대 성능 | 보일러플레이트, 수정 시 N곳 |
| `Any` | 코드 한 벌, 섞어 담기 | 타입 안전성(캐스팅·크래시), 박싱 |
| `any P` | 코드 한 벌, 섞어 담기, 제약 범위 안에서는 안전 | 박싱, 런타임에 한 번 더 주소를 찾아가는 비용, 타입 정체성, 특수화 불가 |
| 공통 상위 클래스 | 코드 한 벌, 섞어 담기 | class 전용(값 타입 불가), 다운캐스팅 |
| 코드 생성(매크로 등) | 손 복붙 제거 | 결과물은 여전히 여러 벌, 빌드 복잡도 |
| **제네릭** | 코드 한 벌, 타입 안전, 특수화 시 정적 성능 | 섞어 담기 불가 (아래 "언제 쓰면 안 되는가") |

- `any P`에서 컴파일 시점과 런타임의 구분
  - 컴파일 시점: P 채택 여부, **부를 수 있는 멤버(P가 약속한 것만)** 검사 → `pet.bark()`는 컴파일 에러
  - 런타임: 상자 속 실제 타입, 저장 방식, 실행할 구현
- (미정리) `pet.eat()`의 경로: 상자에 함께 실려 온 protocol witness table 경유 — 힌트 후 답변이라 미확정
- (미정리) **디스패치와 저장 위치는 별개 축.** 디스패치 = 어느 코드를 실행하나, 스택/힙 = 값을 어디에 두나. "동적 디스패치 = 힙 할당" 혼동이 반복 오답의 뿌리
  - existential 컨테이너: 작은 값은 인라인 버퍼(3워드)에 직접, 큰 값만 힙에 박싱

### 언제 쓰면 안 되는가
핵심 한 줄: **타입 파라미터는 호출자가 컴파일 시점에 하나 채우는 칸이다.** 조건 하나라도 깨지면 표현 불가.

- 표현 불가
  - 컴파일 시점에 알 수 없음 — 서버 JSON의 `type` 필드로 모델을 고르는 경우
  - 실행 중 다른 타입으로 바꿔 끼워야 함
  - (미정리) 서로 다른 타입을 섞어 담아야 함(이종 컬렉션) — `[T]`는 배열 전체에 T 하나
  - 직접 만든 제네릭 타입은 `Stack<Dog>` ≠ `Stack<Animal>` (Array 등 표준 컬렉션만 특별 변환)
- (미정리) 대신 쓸 것 — `[T]`가 안 되는 이유와 대안을 고르는 기준은 별개
  - enum: 닫힌 집합(서버 스펙이 정한 몇 종류), switch 누락을 컴파일러가 잡음
  - `[any Animal]`: 열린 집합(종류가 계속 늘거나 다른 모듈이 추가), 공통 인터페이스만 쓸 때
- 표현은 되지만 안 쓰는 편이 나은 경우 — **하·전·크·경**
  - **하**나뿐: 타입이 하나뿐인 추측성 일반화. 가독성·에러 메시지만 나빠짐
  - **전**염: `ViewModel<R: Repository>`를 가진 쪽도 제네릭이 되어 위로 번짐. 경계에서 `any`로 끊는 선택지
  - **크**기: 특수화 사본만큼 바이너리 증가
  - **경**계: 모듈 경계에서 특수화 불발 → "제네릭이라 빠르다" 기대 불가
- WWDC22 권장: 기본은 `some`, 임의의 값을 저장해야 할 때 `any`로

### 실전 적용
API 응답 디코딩 함수.

```swift
func decode<T: Decodable>(from data: Data) throws -> T
let user: User = try decode(from: data)              // 반환 문맥으로 T 결정

func decode<T: Decodable>(_ type: T.Type, from data: Data) throws -> T
print(try decode(User.self, from: data))             // 문맥 없는 자리: 메타타입 인자로 T 결정
```

- `T: Decodable` 제약 → 본문에서 `JSONDecoder().decode(T.self, from:)` 호출 가능
- `decode<User>(from:)` 불가 — 제네릭 **타입**은 `Stack<Int>()`처럼 꺾쇠 지정 가능, 제네릭 **함수**는 불가. T는 인자·반환 문맥에서 추론
  - Swift 6.4: `cannot explicitly specialize global function` 경고 + `generic parameter 'T' could not be inferred` 에러
- `T.Type` = 메타타입의 타입(시그니처) / `User.self` = 메타타입 값(호출, 소문자)
- 두 방식 모두 T를 정하는 것은 **호출하는 줄**(`: User`, `User.self`)
- 표준 라이브러리의 뼈대: `Array<Element>`, `Dictionary<Key, Value>`, `Optional<Wrapped>`, `Result<Success, Failure>`

### 기반 개념 (미정리)
제네릭 본문은 **T를 모르는 채 한 번만 타입 체크되고, 한 번만 컴파일된다.** 그걸 받치는 것들.

| 기반 | 역할 | 빼면 |
| --- | --- | --- |
| [[Protocol]] 제약 | T로 할 수 있는 일을 계약으로 한정 → 본문을 T 없이 검사 | 맨 `<T>`는 복사·저장·전달뿐, `==`도 불가 |
| 정적 타입 검사 | 호출 줄마다 제약 만족을 컴파일 시점에 확인 | `Any`처럼 런타임 캐스팅·크래시로 회귀 |
| [[witness table]] | 제약을 실행 시점에 이행하는 주소록 (숨은 인자) | 범용 한 벌 불가 → 타입마다 사본 필수 |
| [[타입 메타데이터 (Type Metadata)]] | 모르는 T의 크기·복사·해제 방법 (숨은 인자) | T 값 복사·해제 불가 |

- 특수화는 기반이 아니라 그 위의 최적화층
- 프로토콜 제약 칸만 재인출 통과

### 더 파볼 질문
재개 시 먼저 **디스패치 vs 저장 위치** 축 분리부터. 이어서 재인출 3라운드 미통과 8문항:

1. `contains([1, 2, 3], 2)` — `T = Int`는 언제·누가 / 최적화 전후 실행 코드 / `==` 주소는 어디서·언제
2. SPM `public` 제네릭(`@inlinable` 없음) — 앱 타깃 안일 때 대비 실행 코드, `==` 경로, 이유
3. `let pet: any Animal = Dog()` — `pet.bark()`의 문제 시점, `pet.eat()`의 경로
4. `<T: Animal>` · `some Animal` · `any Animal` 파라미터 — 누가·언제·근거
5. 반환 `some` — 누가·언제, 컴파일러는 아는가, 파라미터 `some`과 무엇이 뒤집혔나
6. Dog·Cat 섞인 피드 리스트 — `[T]` 불가 이유, 대안 둘과 선택 기준
7. `contains<T: Equatable>` 본문의 타입 체크·복사/해제·올바른 `==`를 각각 받치는 기반
8. Debug에서 Int·String 호출이 같은 본문을 쓰면서도 각자의 `==`를 부르는 이유

- [[Opaque Type]]의 "결정권 축" 미정리와 같은 질문 (4·5번)
- 이번 세션 밖 갈래: `@inlinable`과 SE-0193, Cross-Module Optimization

### 출처
- [Swift Book — Generics](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/generics/) · [Opaque and Boxed Protocol Types](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/opaquetypes/)
- WWDC 2016 [Understanding Swift Performance](https://developer.apple.com/videos/play/wwdc2016/416/) (Generic Code 파트)
- WWDC 2022 [Embrace Swift generics](https://developer.apple.com/videos/play/wwdc2022/110352/) · [Design protocol interfaces in Swift](https://developer.apple.com/videos/play/wwdc2022/110353/)
- 2017 LLVM Developers' Meeting "Implementing Swift Generics" (Slava Pestov, John McCall)
- [SE-0341 Opaque Parameter Declarations](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0341-opaque-parameters.md) · [SE-0193 Cross-module inlining and specialization](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0193-cross-module-inlining-and-specialization.md)
- [Generics Manifesto](https://github.com/swiftlang/swift/blob/main/docs/GenericsManifesto.md) · Swift.org 블로그 [Whole-Module Optimization in Swift 3](https://www.swift.org/blog/whole-module-optimizations/)
- 실측: Swift 6.4 (`swiftc -emit-ir`, `-emit-sil`, `nm`)
