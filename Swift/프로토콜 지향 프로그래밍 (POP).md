# 프로토콜 지향 프로그래밍 (POP)
추상화의 출발점을 class 상속이 아니라 [[Protocol]]에 두는 Swift의 설계 방식(Protocol-Oriented Programming). OOP(class 상속)는 POP가 푸는 문제를 설명하는 데 필요한 만큼만 다룬다.

- 도구: protocol(계약), protocol extension(공통 구현), 제네릭, 값 타입(struct · enum)
- 언어 기능이 아니라 설계 방식. OOP와 배타적이지 않고 한 코드베이스에서 섞여 쓰임
- Swift 2.0(2015)에 protocol extension이 들어오면서 이름이 붙음
- 지침: **class로 시작하지 말고 protocol로 시작**

### 왜 필요한가

class 상속만으로 추상화와 코드 재사용을 설계하면 생기는 문제는 세 단어로 묶인다. **공유 · 침습 · 소실.**

- **공유**: class는 참조 타입. 같은 인스턴스를 든 한쪽에서 값을 바꾸면 다른 쪽도 바뀜 ([[값 의미론 (Value Semantics)]])
- **침습**
  - 하나의 class는 하나만 상속 가능 → 무관한 기능이 한 부모에 몰리고 계층의 뎁스가 점점 늘어남
  - 부모의 프로퍼티와 메서드가 전부 같이 상속됨. 쓰지 않아도 그대로 가지고 있어야 함
  - 부모는 타입을 정의할 때 정해야 함. 이미 있는 타입에 나중에 붙일 수 없음
- **소실**: 부모 타입으로 추상화하면 구체 타입이 사라짐. 컴파일러는 모르고 런타임에만 알 수 있어 다운캐스트가 필요
- **값 타입 배제**: `Int` · `String` · 직접 만든 struct는 값 타입이라 class 상속 자체가 불가능 ([[struct가 상속을 지원하지 않는 이유]])

소실의 예

```swift
// 상속: other가 Shape로만 보여서 다운캐스트가 필요
class Shape {
    func isLarger(than other: Shape) -> Bool { fatalError() }
}
final class Circle: Shape {
    var radius = 0.0
    override func isLarger(than other: Shape) -> Bool {
        radius > (other as! Circle).radius      // 다른 도형이 들어오면 크래시
    }
}
```

```swift
// 프로토콜: Self가 "나와 같은 타입"을 컴파일 타임에 보장
protocol Sizable {
    func isLarger(than other: Self) -> Bool
}
struct Circle: Sizable {
    var radius = 0.0
    func isLarger(than other: Circle) -> Bool { radius > other.radius }
}
```

POP가 주는 것
- 값 타입도 채택 가능
- 하나의 타입이 여러 프로토콜을 동시에 채택 가능
- 필요한 계약만 골라 채택. 쓰지 않는 저장 프로퍼티를 떠안지 않음
- extension으로 이미 있는 타입에 나중에 채택 가능 (소급 채택)
- `Self` · `associatedtype`으로 타입 관계를 컴파일 타임에 유지

### 동작 방식

네 조각으로 이루어진다.

```
① protocol              계약. "무엇을 할 수 있어야 하는가"만 선언
② protocol extension    계약 위에 얹는 공통 구현
③ 채택                  struct · enum · class가 계약을 만족한다고 선언. 여러 개 동시에, 나중에도 가능
④ 사용                  <T: P> · some P · any P 로 "P를 만족하는 무엇"을 받음
```

```swift
protocol Greeter {
    var name: String { get }                      // 요구사항: 채택 타입이 제공
}
extension Greeter {
    func greet() -> String { "안녕, \(name)" }      // 요구사항 위에 얹은 공통 구현
}

struct Robot: Greeter { let name: String }        // name만 구현하면 greet()가 따라옴
extension Int: Greeter {                          // 이미 있는 타입에 소급 채택
    var name: String { "\(self)번" }
}
```

- 요구사항 하나만 구현하면 extension의 구현이 따라옴
- extension은 요구사항만 써서 구현함. 채택 타입의 저장 프로퍼티는 알지 못함
- 내가 만들지 않은 타입에도 채택 가능

**요구사항과 extension 전용 메서드**

- `protocol { }` 안에 선언한 것만 요구사항. 채택 타입이 자기 구현으로 갈아끼울 수 있는 자리
- 기본 구현이 있어도 요구사항은 요구사항. 채택 타입이 구현하지 않을 때만 기본 구현이 쓰임
- extension에만 있는 메서드는 갈아끼우는 자리가 아님. 채택 타입에 같은 이름을 만들어도 이름만 같은 별개 메서드
- 구분은 "필수 · 선택"이 아니라 **요구사항 · extension 전용**
- 메커니즘은 [[메서드 디스패치 (Method Dispatch)]]

**받는 쪽의 표기**

- `<T: P>` · `some P`: 타입이 하나로 고정. 구체 타입 정보 유지
- `any P`: 서로 다른 타입을 한 변수 · 한 배열에 담을 수 있음. 구체 타입 정보는 가려짐
- 고르는 기준은 [[Opaque Type]]

### 대안과 트레이드오프

비교 대상: **여러 타입에서 추상화와 코드 재사용을 얻는 방법** / 판단 기준: 무엇을 공유할 수 있는가(계약 · 구현 · 저장 프로퍼티), 값 타입이 참여할 수 있는가

| 방법 | 얻는 것 | 잃는 것 |
| --- | --- | --- |
| **프로토콜 + extension (POP)** | 값 타입 참여, 다중 채택, 소급 채택, 타입 관계 유지 | 저장 프로퍼티의 값 공유 · 초기화 불가, `super` 없음, extension 전용 메서드 함정 |
| class 상속 (OOP) | 저장 프로퍼티와 구현을 한 번에 공유, `super` 호출, 공유 identity | 단일 상속, 참조 의미론 강제, 계층 결합 |
| 합성 (객체를 프로퍼티로 보유) | 상태 소유가 명시적, 값 타입 유지, 교체 가능 | 프로퍼티를 직접 관리해야 해 관리 요소와 전달 코드 증가 |
| 제네릭 | 타입 관계 유지, 최적화 여지 | 서로 다른 타입을 한 컬렉션에 담을 수 없음 |
| 클로저 주입 | 비교적 간단, 교체가 쉬움 | 계약에 이름이 없음, 캡처로 인한 메모리 누수 위험 ([[클로저 (Closure)]]) |
| enum + switch | 닫힌 집합, 빠뜨린 case를 컴파일러가 잡음 | 외부에서 새 종류 추가 불가 |

- 싱글톤은 이 문제의 해법이 아님. 재사용은 되지만 추상화가 없고, 전역이라 화면 · 객체마다 따로 쓸 수 없음 ([[싱글톤 패턴 (Singleton Pattern)]])
- POP와 합성은 경쟁하지 않고 같이 쓰임. 계약과 공통 구현은 프로토콜이, 저장 공간은 합성이 맡음

**저장 프로퍼티와 로직을 여러 타입이 똑같이 가져야 할 때**

- extension만으로는 불가능. 저장 프로퍼티에 값을 저장하고 초기화하지 못함
- 저장 프로퍼티와 로직을 가진 타입을 따로 만들고, 그 인스턴스를 프로퍼티로 보유
- 비용: 채택 타입마다 프로퍼티 선언이 필요하고 코드가 늘어남

```swift
struct LoadingState {                               // 저장 프로퍼티와 로직을 한 곳에
    private(set) var isLoading = false
    mutating func start() { isLoading = true }
    mutating func stop()  { isLoading = false }
}

protocol Loadable {
    var loading: LoadingState { get set }           // 계약: 저장 공간은 채택 타입이 제공
}
extension Loadable {
    var isLoading: Bool { loading.isLoading }       // 공통 구현
}

struct FeedModel: Loadable { var loading = LoadingState() }
```

### 언제 쓰면 안 되는가

**class를 골라야 하는 경우**

- 여러 곳이 같은 인스턴스를 공유하며 데이터를 함께 바꿔야 할 때 (identity)
- UIKit처럼 프레임워크가 제공하는 class를 상속해서 써야 할 때
- `deinit`이 필요할 때 (복사 가능한 struct에는 `deinit`이 없음)
- Objective-C 상호운용이 필요할 때

**POP의 함정과 비용**

- extension에 저장 프로퍼티를 둘 수 없음 → 저장 공간 공유는 합성으로
- 기본 구현이 구현 누락을 가림. 메서드 이름을 오타 내도 컴파일러는 조용히 기본 구현을 씀
- extension 전용 메서드는 채택 타입에서 재정의되지 않음 (아래 예)
- `any P`는 호출이 한 단계 더 거치고 구체 타입 정보를 가림. 습관적으로 쓰지 않음
- 구현체가 하나뿐인 타입마다 프로토콜을 붙이는 과잉 추상화. 구체 타입으로 시작하고 필요해질 때 일반화

```swift
protocol Speaker { func speak() }                 // 요구사항
extension Speaker {
    func speak() { print("기본 speak") }
    func intro() { print("나는 Speaker") }          // extension 전용
}
struct Robot: Speaker {
    func speak() { print("삐빅") }
    func intro() { print("나는 Robot") }
}

let r = Robot()
let s: any Speaker = r
r.intro()   // 나는 Robot
s.intro()   // 나는 Speaker   ← 같은 값인데 결과가 다름
s.speak()   // 삐빅
```

- `intro`는 값이 실제로 무엇인지가 아니라 **호출하는 코드가 그 값을 무슨 타입으로 알고 있는지**로 정해짐
- 타입별로 갈아끼워야 하는 메서드라면 요구사항으로 올림

**실패 양상**

- 크래시 없이 **조용히 다른 구현이 불림**
- 컴파일 에러도 경고도 없어 알아채기 어려움

### 실전 적용

- **표준 라이브러리**: `Sequence` → `Collection` 계층이 전부 프로토콜
  - 요구사항 몇 개만 구현하면 `map` · `filter` · `reduce`가 extension에서 따라옴
  - `Int` · `Array` · `String`이 모두 struct라 상속으로는 묶을 수 없음
  - `==`만 구현하면 `!=`가 따라옴 ([[Equatable]])
- **SwiftUI**: [[View]]가 프로토콜이고 뷰는 struct
  - 뷰가 일시적인 "화면 설명" 값이라 identity가 필요 없음 ([[값으로서의 View (View as Value)]])
  - `.padding()` 같은 modifier는 `View`의 extension 메서드
- **UIKit**: class를 상속받아 쓰는 OOP 방식
  - 뷰가 화면 트리에 오래 붙어 있는 객체라 identity와 공유 상태가 본질
  - 다만 delegate · dataSource는 프로토콜 + 합성. 서브클래싱 없이 동작을 주입 ([[Delegate 패턴]])
- **테스트 대역**: 의존 대상을 프로토콜로 받으면 테스트에서 가짜 구현으로 교체 가능

### 기반 개념

- [[Protocol]] — 계약과 요구사항
- [[값 의미론 (Value Semantics)]] — 값 타입이 추상화에 참여하는 전제. OOP 쪽 기반은 참조 의미론
- [[제네릭 (Generics)]] — `<T: P>` 제약. 타입 정보를 잃지 않고 "P를 만족하는 무엇"을 받는 수단
- [[Opaque Type]] — `some P`와 `any P`
- [[메서드 디스패치 (Method Dispatch)]] — 요구사항과 extension 전용 메서드가 다르게 동작하는 이유

### 더 파볼 질문

- extension 전용 메서드가 호출부의 타입으로 고정되는 이유를 자료 없이 설명할 수 있는가 ([[메서드 디스패치 (Method Dispatch)]])
- `<T: P>`와 `any P`는 "P를 만족하는 값"을 받는 방식이 어떻게 다른가
- `associatedtype`이 있는 프로토콜을 `any`로 쓸 때 무엇이 제한되는가
- class가 프로토콜을 채택하고 기본 구현을 쓸 때, 서브클래스의 구현이 불리지 않는 경우
- 조건부 준수(`extension Array: Equatable where Element: Equatable`)는 어떤 문제를 푸는가

### 관련

- [[Protocol]]
- [[struct가 상속을 지원하지 않는 이유]] — 상속 대신 프로토콜과 합성
- [[값 의미론 (Value Semantics)]]
- [[메서드 디스패치 (Method Dispatch)]]
- [[Opaque Type]]
- [[존재 타입 (Existential Type)]]
- [[클로저 (Closure)]]
- [[싱글톤 패턴 (Singleton Pattern)]]
- [[Swift]]

### 출처

- WWDC 2015 "Protocol-Oriented Programming in Swift" (Session 408)
- WWDC 2022 "Embrace Swift generics" (Session 110352)
- The Swift Programming Language — [Protocols](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/protocols/), [Extensions](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/extensions/)
- Apple Developer Documentation — [Choosing Between Structures and Classes](https://developer.apple.com/documentation/swift/choosing-between-structures-and-classes)
