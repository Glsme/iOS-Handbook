# 제네릭 (Generics)
타입을 매개변수로 받아, 코드 한 벌을 여러 타입에 타입 안전하게 재사용하는 기능. 
[[Protocol]] 제약(`<T: P>`)과 짝을 이루고, `some`·`any`와의 관계는 [[Opaque Type]]으로 이어진다.

### 왜 필요한가
- 타입별 복붙(`IntStack`, `StringStack`): 타입이 늘 때마다 보일러플레이트 증가, 수정 시 N곳
- `Any` 한 벌: 보일러플레이트는 없지만 **타입 안전성 상실**
  - `push("10")`은 그대로 통과, `pop()` 후 `as! Int`에서 런타임 크래시 — 원인과 먼 곳에서 터짐
  - `as?`로 꺼내면 크래시 없이 조용히 `nil`
- **제네릭 = 재사용 + 타입 안전성을 동시에.** 컴파일 시점에 타입이 결정되어, 같은 실수가 컴파일 에러로 드러난다.
- 하나인 것은 **정의(설계도)**. `Stack<Int>`와 `Stack<String>`은 서로 다른 타입이라 대입 불가

### 내부 동작

#### 누가·언제 정하나
"누가"의 답은 코드를 쓴 쪽인 **호출부 / 구현부** 둘뿐이고, "언제"의 답은 **컴파일 시점 / 실행 시점**이다. 런타임과 컴파일러는 "누가"의 답이 아니다.

타입 파라미터는 값 파라미터와 같은 규칙을 따른다. **파라미터는 호출부가, 반환값은 구현부가 채운다.**

| | 값의 세계 | 타입의 세계 |
| --- | --- | --- |
| 파라미터 | `square(3)`의 `3` — 호출부, 실행 시점 | `<T>` · 파라미터 `some` — 호출부, 컴파일 시점 |
| 반환 | `seven()`의 `7` — 구현부 | 반환 `some` — 구현부, 컴파일 시점 |

| 선언 | 누가 | 언제 | 모르는 쪽(코드) | 컴파일러 |
| --- | --- | --- | --- | --- |
| `<T: Animal>` · 파라미터 `some Animal` | 호출부 | 컴파일 시점 | 함수 본문 | 앎 |
| 반환 `some Animal` | 구현부 | 컴파일 시점 | 호출부 | 앎 |
| 파라미터 `any Animal` | 호출부 | 실행 시점 | 함수 본문 | 모름 |
| 반환 `any Animal` | 구현부 | 실행 시점 | 호출부 | 모름 |

- 컴파일러는 결정자가 아니라 **인자를 읽어 T 칸을 대신 적고(추론), 제약을 검사하는 쪽**
- 파라미터 `some Animal` = `<T: Animal>`의 축약(SE-0341). 실측 SIL 시그니처가 같음
  - `feedG<T: Animal>` → `<T where T : Animal> (T) -> Int`
  - `feedS(_: some Animal)` → `<τ_0_0 where τ_0_0 : Animal> (τ_0_0) -> Int`
- 반환 `some`은 결정권이 뒤집힘. **정하는 쪽은 알고, 반대쪽 코드는 모름**
  - 실측: 호출부에서 `a.bark()` → `value of type 'some Animal' has no member 'bark'`, 같은 코드의 `a.eat()`은 `-O`에서 `return 1`로 통째로 펼쳐짐 (컴파일러는 Dog임을 앎)
- `any Animal`: 꺾쇠 없는 일반 함수. 타입은 `any Animal` 하나로 고정, 상자 속 내용물만 달라짐
  - `let pet: any Animal = Bool.random() ? Dog() : Cat()` — 무엇을 넣을지 쓴 것은 호출부 코드, 런타임은 그 줄을 실행할 뿐
  - 내용물은 실행해야 확정 → 함수 본문을 컴파일하는 시점에는 알 수 없음

#### 실행 코드: 범용 한 벌 + 숨은 인자
기본 상태의 제네릭 함수는 **본문 한 벌**이다. 타입마다 복사하지 않는다(C++ 템플릿과 다른 점).

```
// 우리가 쓴 코드
func feed<T: Animal>(_ a: T) { a.eat() }

// 컴파일러가 만드는 함수 (개념 모델)
feed(a, T: 타입 메타데이터, T_Animal: witness table)

// Debug IR 호출부 실측 — 같은 함수, 마지막 두 인자만 다름
call feed<A>(…, type metadata for Dog, protocol witness table for Dog : Animal)
call feed<A>(…, type metadata for Cat, protocol witness table for Cat : Animal)
```

- **타입 메타데이터**: 타입 자체의 정보(크기·정렬·복사·해제 방법) → 모르는 T를 복사·해제하는 근거
- **protocol witness table**: 프로토콜 요구사항의 구현 주소록 → 본문의 `a.eat()`이 Dog의 `eat`에 도착하는 경로
- 숨은 인자 개수 = 타입 메타데이터 1개 + 제약한 프로토콜마다 witness table 1개 (Debug IR 실측)
  - `<T>` → 1개. 프로토콜이 없으니 witness table도 없음
  - `<T: Animal>` → 2개
  - `<T: Animal & CustomStringConvertible>` → 3개
- 복사는 타입 메타데이터의 일. 제약 없는 `<T>`도 값을 복사하는데, 그때 witness table은 아예 없음
- **주소는 본문 안이 아니라 호출할 때마다 바깥에서 들어온다.** 본문이 하나인데 Dog의 주소를 박아 두면 Cat 호출도 Dog의 `eat`을 부르게 되기 때문이다.
- 숨은 인자는 호출마다 새로 만드는 값이 아님. 바이너리에 들어 있는 표의 주소 (Dog·Cat 같은 비제네릭 타입 실측, [[메서드 디스패치 (Method Dispatch)]])

#### 특수화
- **특수화** = 본문 복제, 타입 전용 사본 생성 → 숨은 인자 사라짐, 정적 호출
- **인라인** = 호출 자리에 본문을 붙여 넣기
- 별개 단계, 특수화가 먼저. `contains<T: Equatable>`를 `@inline(never)`로 실측: Int·String 사본(`Si_Tg5`, `SS_Tg5`)은 생기고 인라인은 안 됨
- 특수화는 기반이 아니라 성능 보너스. 없어도 동작은 같음

특수화의 세 관문 — 모두 통과해야 일어난다.

| 관문 | 통과 | 불통과 |
| --- | --- | --- |
| 최적화 레벨 | `-O`, `-Osize` (Release) | `-Onone` (Debug) |
| 호출 줄에서 구체 타입이 보임 | `feed(Dog())` | `any P`에서 꺼낸 값, 특수화 안 된 바깥 제네릭 |
| 본문이 보임 | 같은 파일, 같은 모듈 + WMO, 다른 모듈 + `@inlinable`, 다른 모듈의 아주 작은 본문(Release + WMO) | 파일 단위 컴파일의 다른 파일, 다른 모듈의 큰 본문(`@inlinable` 없음) |

모듈 경계 실측(Swift 6.4) — 앱 쪽 오브젝트 파일에 범용 함수 호출이 남는지로 확인. 동작은 모든 칸에서 같고 속도만 다르다.

| 라이브러리 빌드 | 한 줄짜리 본문 | 반복문이 든 큰 본문 | `@inlinable` 본문 |
| --- | --- | --- | --- |
| Release 기본 (SwiftPM `-c release`) | 범용 호출 없음 | 범용 호출 남음 | 범용 호출 없음 |
| Release + library evolution | 남음 | 남음 | 없음 |
| Debug | 남음 | 남음 | 남음 |

- 범용 호출이 남음 = 앱이 라이브러리의 본문 한 벌을 부르며 타입 메타데이터와 witness table을 넘김. Release인데 Debug와 같은 모습
- 작은 본문은 `@inlinable` 없이도 컴파일러가 모듈 밖에 자동 공개 (기본 Cross-Module Optimization)
  - 실측: `-O`이고 library evolution이 꺼져 있으면 드라이버가 `-enable-default-cmo`를 넘김. 효과는 WMO일 때만 나타나고, WMO 없이 `-O`만 주면 한 줄짜리 본문도 범용 호출
  - 작은지 큰지는 컴파일러가 판단 → 확실히 하려면 `@inlinable`
- library evolution = 바이너리로 배포하는 프레임워크용 설정 ([[Static vs Dynamic Library · Framework]]). 자동 공개가 꺼져 `@inlinable`만 통함
- Xcode 기본값: Debug = Incremental + `-Onone`, Release = Whole Module + `-O` → Debug 속도로 제네릭 비용 판단 금지
- `@inlinable`의 대가: 본문이 공개 인터페이스의 일부가 됨, internal 참조에 `@usableFromInline` 필요, 본문 변경 시 클라이언트 재컴파일 필요

> 관문을 다 통과해도 재귀로 타입이 끝없이 커지는 경우 등은 옵티마이저 휴리스틱이 제한한다. 작은 본문 자동 공개의 크기 경계와 함께 컴파일러 구현 세부라 공개 문서로 확인하지 못했다.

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
- `pet.eat()`의 경로: 상자에 함께 실린 protocol witness table에서 `eat`의 주소를 꺼내 호출
  - 상자 실측: 5워드(40바이트) = 값 버퍼 3 + 타입 메타데이터 1 + witness table 1
- **디스패치와 저장 위치는 별개 축.** 디스패치 = 어느 코드를 실행하나, 저장 위치 = 값을 어디에 두나. "동적 디스패치 = 힙 할당"이 아님
  - existential 컨테이너: 작은 값은 인라인 버퍼(3워드)에 직접, 큰 값만 힙에 박싱

| | 값이 제자리(인라인) | 값이 힙 |
| --- | --- | --- |
| 정적 디스패치 | struct 메서드, 특수화된 제네릭 | `final class` 메서드 |
| 동적 디스패치 | `any P`에 든 작은 struct(3워드 이하), 특수화 안 된 제네릭 | `any P`에 든 큰 struct(박싱), 클래스의 재정의 가능한 메서드 |

### 언제 쓰면 안 되는가
핵심 한 줄: **타입 파라미터는 호출부가 컴파일 시점에 하나 채우는 칸이다.** 조건 하나라도 깨지면 표현 불가.

- 표현 불가
  - 컴파일 시점에 알 수 없음 — 서버 JSON의 `type` 필드로 모델을 고르는 경우
  - 실행 중 다른 타입으로 바꿔 끼워야 함
  - 서로 다른 타입을 섞어 담아야 함(이종 컬렉션) — `feedAll<T: Animal>(_ xs: [T])`에 `[Dog(), Cat()]`을 넘기면 T가 2개의 타입이 되어야 함
    - `T = Dog`이면 `[Dog]`라 `Cat()`이 안 맞고, `T = Cat`이면 `Dog()`가 안 맞음 → 맞는 T 없음
    - 컴파일 에러: `conflicting arguments to generic parameter 'T' ('Cat' vs. 'Dog')`
    - 메모리 크기와 무관. 크기가 같은 두 타입이어도 같은 에러
  - 직접 만든 제네릭 타입은 `Stack<Dog>` ≠ `Stack<Animal>` (Array 등 표준 컬렉션만 특별 변환)
- 섞어 담을 때 대신 쓸 것 — 기준은 "새 종류가 생기면 어떻게 되길 바라나"
  - enum: 개수가 정해져 있고 개발자가 전부 통제할 때(닫힌 집합, 서버 스펙이 정한 몇 종류). case를 추가하면 빠뜨린 `switch`를 컴파일러가 잡음(`switch must be exhaustive`)
  - `[any Animal]`: 타입이 계속 추가될 때(열린 집합, 다른 모듈이 추가). 새 타입이 Animal만 채택하면 기존 코드 수정 없이 들어옴
  - `[Animal]`은 `[any Animal]`의 옛 표기. 별개 방법이 아님
- 표현은 되지만 안 쓰는 편이 나은 경우 — **하·전·크·경**
  - **하**나뿐: 타입이 하나뿐인 추측성 일반화. 가독성·에러 메시지만 나빠짐
  - **전**염: `ViewModel<R: Repository>`를 가진 쪽도 제네릭이 되어 위로 번짐. 경계에서 `any`로 끊는 선택지
  - **크**기: 특수화 사본만큼 바이너리 증가
  - **경**계: 모듈 경계에서 본문이 큰 제네릭은 특수화 불발 → "제네릭이라 빠르다" 기대 불가 (위 "특수화" 실측)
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

### 기반 개념
제네릭 본문은 **T를 모르는 채 한 번만 타입 체크되고, 한 번만 컴파일된다.** 그걸 받치는 것들.

| 기반 | 역할 | 빼면 |
| --- | --- | --- |
| [[Protocol]] 제약 | T로 할 수 있는 일을 계약으로 한정 → 본문을 T 없이 검사 | 맨 `<T>`는 복사·저장·전달뿐, `==`([[Equatable]])도 불가 |
| 정적 타입 검사 | 호출 줄마다 제약 만족을 컴파일 시점에 확인 | `Any`처럼 런타임 캐스팅·크래시로 회귀 |
| [[witness table]] | 제약을 실행 시점에 이행하는 주소록 (숨은 인자) | 범용 한 벌 불가 → 타입마다 사본 필수 |
| [[타입 메타데이터 (Type Metadata)]] | 모르는 T의 크기·복사·해제 방법 (숨은 인자) | T 값 복사·해제 불가 |

- 제약은 한 줄짜리 계약. **본문에게는 권리, 호출부에게는 의무.** 둘 다 컴파일 시점
  - 권리: 프로토콜이 약속한 멤버를 본문에서 써도 됨. 본문은 호출부가 넘길 타입이 프로토콜을 채택하는지 모르는 채 컴파일되므로, 제약이 없으면 쓸 수 없음
  - 의무: 호출부는 프로토콜을 준수하는 타입만 넘길 수 있음
- 제약을 떼고 붙이면 에러가 나는 줄이 옮겨 감 (실측)
  - `<T>`: 본문에서 `value of type 'T' has no member 'eat'`. 호출부는 `feed(3)`도 통과
  - `<T: Animal>`: 본문 통과. 호출부 `feed(3)`에서 `global function 'feed' requires that 'Int' conform to 'Animal'`
- witness table은 제약이 하는 일이 아니라, 그 권리를 실행 시점에 행사하는 수단
- 특수화는 기반이 아니라 그 위의 최적화층

### 더 파볼 질문
- 제약이 하는 일(권리·의무)과 그 수단(witness table)을 섞지 않고 말할 수 있는가 — 재인출에서 가장 늦게 통과한 지점
- 숨은 인자 둘 중 복사·해제가 어느 쪽 일인지 제약 없는 `<T>`를 예로 설명할 수 있는가
- 작은 본문이 모듈 밖에 자동 공개되는 크기 경계는 어디인가. Xcode로 빌드한 프레임워크·패키지에서도 같은가 (재지 않음)
- `@inlinable`과 SE-0193, Cross-Module Optimization의 관계
- 제네릭 타입(`Stack<Int>`)의 메타데이터는 언제·어디에 만들어지는가
- [[Opaque Type]]의 "결정권 축" 미정리 칸은 위 "누가·언제 정하나" 표와 같은 질문

### 관련
- [[Opaque Type]] — `some`의 결정권, `any`와의 대비
- [[존재 타입 (Existential Type)]] — `any P`의 상자와 사용 제한
- [[Protocol]] — 제약의 재료
- [[메서드 디스패치 (Method Dispatch)]] — witness table 경유 호출
- [[Equatable]] — 제약 예시의 단골

### 출처
- [Swift Book — Generics](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/generics/) · [Opaque and Boxed Protocol Types](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/opaquetypes/)
- WWDC 2016 [Understanding Swift Performance](https://developer.apple.com/videos/play/wwdc2016/416/) (Generic Code 파트)
- WWDC 2022 [Embrace Swift generics](https://developer.apple.com/videos/play/wwdc2022/110352/) · [Design protocol interfaces in Swift](https://developer.apple.com/videos/play/wwdc2022/110353/)
- 2017 LLVM Developers' Meeting "Implementing Swift Generics" (Slava Pestov, John McCall)
- [SE-0341 Opaque Parameter Declarations](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0341-opaque-parameters.md) · [SE-0193 Cross-module inlining and specialization](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0193-cross-module-inlining-and-specialization.md)
- [Generics Manifesto](https://github.com/swiftlang/swift/blob/main/docs/GenericsManifesto.md) · Swift.org 블로그 [Whole-Module Optimization in Swift 3](https://www.swift.org/blog/whole-module-optimizations/)
- 실측: Swift 6.4 (`swiftc -emit-ir`, `-emit-sil`, `nm`, SwiftPM 두 모듈 빌드)
