# Static vs Dynamic Library · Framework
컴파일된 코드를 앱에 **언제 붙이는가**(static / dynamic)와 **어떻게 담는가**(library / framework)의 두 축

- 언어 문법이 아니라 툴체인·OS 레이어. 빌드의 링크 단계(`ld`)와 실행의 로드 단계(`dyld`)에 걸침
- 두 축은 독립. 조합은 네 가지

| | library (코드 파일 하나) | framework (library + 부속품 폴더) |
| --- | --- | --- |
| **static** | `.a` | 안의 바이너리가 `ar` 아카이브 |
| **dynamic** | `.dylib`. iOS에서는 시스템 것만 | 안의 바이너리가 dylib |

### 왜 필요한가

**library / framework라는 단위**
- 내부 코드를 숨긴 채 컴파일된 바이너리로 배포
- 코드를 따로 관리하고 여러 타깃에서 재사용

**붙이는 방식이 static 하나뿐이면**
- 라이브러리 코드를 모든 프로그램이 복사. 실행 파일이 커짐
- 링크 시간이 라이브러리 크기에 비례
- 같은 코드를 프로세스마다 메모리에 따로 올림
- 라이브러리가 바뀌어도 앱을 다시 빌드해야 반영

**dynamic 하나뿐이면**
- 모든 모듈을 앱을 열 때마다 링킹. 런치 지연
- 쓰지 않는 코드도 통째로 번들에 포함

**dynamic의 "바꿀 수 있다"가 닿는 범위**
- 시스템 프레임워크(UIKit 등): OS가 업데이트되면 앱 재빌드 없이 바뀐 프레임워크 사용
- 앱에 embed한 프레임워크: 앱과 함께 서명·배포. 실행 중 교체나 내려받아 교체 불가
- iOS 앱에서 dynamic의 실용적 쓸모: 앱과 app extension이 코드 한 벌 공유

**framework라는 포장**

library는 코드의 집합일 뿐이라 헤더·모듈 정보·리소스를 따로 둬야 한다. framework는 이것들을 library와 함께 폴더 하나로 한 번 더 감싼다.

```
Foo.framework/
├─ Foo          ← 이 파일이 library. 확장자 없음
├─ Headers/
├─ Modules/     ← .swiftmodule, module.modulemap
├─ Info.plist
└─ 리소스
```

- 안의 `Foo`가 아카이브면 static framework, dylib이면 dynamic framework
- 링크·로드 동작은 안에 든 library가 결정. 포장은 동작을 바꾸지 않음
- 포함 관계: XCFramework ⊃ framework ⊃ library ⊃ `.o`

### 내부 동작

**기반: 오브젝트 파일과 심볼**
- 컴파일러는 소스 파일을 하나씩 따로 컴파일. 결과가 `.o`
- `.o`는 **소스 파일 단위**. 안에 심볼(함수·전역 변수의 이름)이 여러 개
- 부르기만 하고 정의가 없는 심볼: 주소가 빈칸. `nm`의 `U`
- 정의가 있는 심볼: `nm`의 `T`
- **링킹은 같은 이름의 빈칸과 정의를 짝지어 주소를 채우는 일**
- static과 dynamic은 이 빈칸을 누가 언제 채우느냐의 차이

**static: 빌드 때 `ld`가 채움**

![[static-linking.gif]]

```
① ar이 .o들을 묶어 libFoo.a 생성 (링크 전 재료)
② ld가 앱의 미정의 심볼 hello 발견
③ 아카이브 목차에서 hello를 정의한 .o만 꺼냄 (선택적 로딩)
④ 그 .o의 코드를 앱 실행 파일에 복사, 주소 확정
⑤ 실행: 실행 파일 하나만 메모리에 올림
```

- 고르는 단위는 `.o`. 같은 `.o`에 든 안 쓰는 함수도 딸려 옴
- `-dead_strip`이 지우는 단위는 심볼
- 아무도 참조하지 않는 모듈은 링크 대상에 있어도 들어오지 않음
- `-ObjC` · `-all_load`는 참조와 무관하게 강제로 가져옴
- `.a`는 빌드가 끝나면 불필요

**dynamic: 실행 때 `dyld`가 채움**

![[dynamic-linking.gif]]

```
① ld가 Foo를 링크까지 끝낸 바이너리(dylib)로 생성
② 앱 링크 시 코드는 복사하지 않고 약속만 기록
   (쓰는 심볼 이름 + 런타임에 라이브러리가 있을 경로)
③ Embed & Sign으로 framework를 앱 번들 Frameworks/에 복사
④ 실행: main() 전에 dyld가
   - 필요한 dylib을 찾아 mmap으로 매핑 (dylib의 dylib도 재귀적으로)
   - fixup: rebase로 포인터를 로드 주소에 맞게 보정, bind로 심볼 주소 채움
   - initializer 실행
⑤ main() 시작
```

- 연결만 해 놓고, 약속의 이행은 앱을 열 때로 미룸
- [[가상 메모리(Virtual Memory)의 개념과 동작 원리|가상 메모리]]에 기댐. dylib의 코드는 읽기 전용이라 여러 프로세스가 물리 메모리 한 벌을 공유
- 변수의 값 같은 쓰기 가능한 데이터는 프로세스마다 따로
- 런치 순서의 세부는 [[dyld와 앱 런치 시퀀스]], 파일 형식은 [[Mach-O 구조]]

**Swift에서 dead strip이 덜 되는 것**
- 오브젝트 파일의 심볼에 `[no dead strip]` 표시가 붙음 (`nm -m`으로 확인)
- 디버그 빌드: `public` · `internal` 모두 표시
- 최적화 빌드: `public`만 표시
- 결과: `-dead_strip`을 켜도 안 쓰는 `public` 함수는 남음. `internal`은 최적화 빌드에서만 제거

> dead strip 결과는 커맨드라인 `swiftc`로 파일 하나짜리 macOS 모듈을 빌드해 확인한 것이다.
> Xcode의 iOS 릴리스 빌드에서 같은지는 확인하지 않았다. 표시가 붙는 이유도 확인하지 못했다.

### 대안과 트레이드오프

비교 대상: **따로 만든 코드를 앱에 붙이는 방법** / 판단 기준: 빌드 시간, 런치 시간, 용량, 코드 공개 여부

| 방식 | 얻는 것 | 잃는 것 |
| --- | --- | --- |
| **static** | 런치 영향 작음, 쓰는 `.o`만 포함, 빌드 후 원본 불필요 | 모듈이 많을수록 링크 시간 증가, 여러 바이너리에 붙이면 사본 중복 |
| **dynamic** | 링크 시간 영향 작음, 여러 바이너리가 한 벌 공유 | dylib마다 로드·fixup이 붙어 런치 지연, 통째로 번들에 포함, dylib마다 DATA 페이지가 따로라 dirty page 증가 |
| 소스 배포 (SPM 소스 패키지) | 설정 단순 | 코드 숨기기 포기, 받는 쪽에서 매번 컴파일 |
| XCFramework | 코드를 숨긴 바이너리 배포, 플랫폼별 묶음. 안에 static · dynamic 모두 가능 | 받는 쪽에서 수정·디버깅 어려움 |
| [[Mergeable Libraries]] | 디버그는 병합하지 않아 dynamic처럼, 릴리스는 병합해 static에 가까운 런치 | 미확인 |

- WWDC22의 지침: 안정된 코드는 static. 둘 사이의 균형점 찾기
- 앱 타깃 하나: 용량·런치 모두 static이 유리. 대가는 링크 시간
- 앱 + extension: static은 타깃마다 복사되어 오히려 용량 증가. dynamic은 한 벌 공유

### 언제 쓰면 안 되는가

**static: 복사에서 나오는 문제**
- 한 프로세스의 두 바이너리가 같은 모듈을 각자 붙임: [[싱글톤 패턴 (Singleton Pattern)|싱글턴]]이 2개. 한쪽에서 바꾼 값이 다른 쪽에서 안 보임
- 위 경우 런타임이 클래스 중복 경고 출력 (`Class ... is implemented in both ...`)
- 앱과 extension이 각자 붙임: 용량 중복
- 자주 바뀌는 코드를 전부 static으로 둠: 빌드 주기 지연
- `.a`는 파일 하나라 리소스를 담지 못함

**싱글턴 개수 세는 규칙**
- 한 프로세스 안: 모듈을 실제로 사용하면서 static으로 붙인 바이너리의 수
- 프로세스가 다르면 링크 방식과 무관하게 항상 따로. 앱과 extension은 dynamic이어도 같은 객체를 보지 않음
- `App ← Pay ← Core`처럼 한 곳(`Pay`)에서만 붙이면 static이어도 1개
- 여러 곳에서 각자 붙였다면 `Core`를 dynamic framework로 바꿔 1개로 만듦

**dynamic: 실행 때로 미루는 데서 나오는 문제**
- embed한 dylib이 많을수록 런치 지연
- embed 누락: 실행 직후 `Library not loaded`로 종료
- 실행 중 코드 교체를 기대하는 경우: iOS에서는 불가
- iOS는 서드파티의 단독 `.dylib` 미지원. dynamic 코드는 framework로 포장해야 함

### 실전 적용

**Xcode**
- 타깃 Build Settings의 **Mach-O Type**: `Dynamic Library` / `Static Library`
- framework 타깃의 기본값은 Dynamic Library
- Dead Code Stripping 설정이 `-dead_strip`에 대응

**Embed 옵션**

링크와 embed는 별개다. 링크는 코드를 잇는 일이고, embed는 파일을 앱 번들에 넣는 일이다.

| 붙이는 것 | 옵션 | 이유 |
| --- | --- | --- |
| dynamic framework | Embed & Sign | 실행 때 번들 안에 있어야 사용 가능 |
| `.a`, 코드만 있는 static framework | Do Not Embed | 이미 링크되어 실행 파일 안에 있음 |
| 리소스를 담은 static framework | Embed & Sign | Xcode 15부터 바이너리는 빼고 리소스만 복사 |

- 예전 Xcode에서 static framework를 embed: 바이너리째 복사되어 용량 낭비, App Store 업로드 거절 사례
- embed된 static 사본은 실행 파일에 약속이 없어 로드되지 않음. 싱글턴 2개 문제와는 다른 경우

**SPM**
- SPM은 포장 형식이 아니라 의존성 도구. 패키지가 내놓는 것은 library product이고 소스로 배포
- `Package.swift`의 `type`으로 결정: `.static` / `.dynamic` / 생략
- Apple 권장은 생략. SwiftPM이 소비자에 맞춰 선택
- binary target은 XCFramework 안의 바이너리가 결정

> `type`을 생략했을 때 Xcode가 실제로 어느 쪽을 고르는지는 포럼 보고에만 근거한다. 대개 static이라고 알려져 있다.

**번들에서 보이는 모습**

```
MyApp.app/
├─ MyApp                     ← static으로 붙은 코드는 이 안에
└─ Frameworks/
   └─ Foo.framework/Foo      ← dynamic으로 붙은 코드
```

**확인 명령**

```
nm Foo.o                 # U: 미정의, T: 정의
nm -m Foo.o              # [no dead strip] 표시 확인
otool -L MyApp           # 실행 파일이 가진 약속(dylib) 목록
file Foo.framework/Foo   # ar archive / dynamically linked shared library
```

### 더 파볼 질문
- dynamic이 메모리를 아끼는 원리를 자료 없이 설명할 수 있는가
- dyld의 매핑 → fixup → initializer 순서와 각 단계의 비용
- Swift가 `public` 심볼에 no dead strip을 붙이는 이유
- Xcode의 iOS 릴리스 빌드에서 `.o`의 단위와 dead strip 결과
- SPM `type` 생략 시 Xcode가 static · dynamic을 고르는 기준
- static framework의 리소스를 코드가 찾는 방법

### 관련
- [[가상 메모리(Virtual Memory)의 개념과 동작 원리]] — dylib 매핑과 코드 페이지 공유
- [[싱글톤 패턴 (Singleton Pattern)]] — static 중복 링크로 2개가 되는 경우
- [[dyld와 앱 런치 시퀀스]] — 실행 때 잇는 과정
- [[Mach-O 구조]] — `.o` · 실행 파일 · dylib의 파일 형식
- [[Mergeable Libraries]] — static과 dynamic의 절충
- [[번들과 리소스 조회]] — framework 안의 리소스 찾기
- [[iOS]]

### 출처
- WWDC22 "Link fast: Improve build and launch times" (선택적 로딩, 약속, dyld, dynamic의 이점과 비용)
- WWDC23 "Meet mergeable libraries" (static · dynamic 트레이드오프, 디버그와 릴리스의 차이)
- Apple 문서 "Creating a static framework" (Mach-O Type, static framework의 embed)
- Apple 문서 "Placing content in a bundle" (iOS의 단독 dylib 미지원)
- Apple 문서 "Reducing your app's launch time" (embed한 프레임워크 수와 런치)
- Apple 문서 PackageDescription `Product.library(name:type:targets:)` (`type` 생략 권장)
- Apple 아카이브 Framework Programming Guide "What are Frameworks?" (framework의 정의와 이점)
- Apple 아카이브 App Extension Programming Guide (embedded framework로 앱과 extension이 코드 공유)
- Apple Technical Note TN2435 (앱 번들에 단독 라이브러리 불가)
- App Review Guideline 2.5.2 (내려받은 코드 실행 금지)
- macOS `man ld` · `man ar` · `man libtool`
- 직접 실험: C · Swift 예제로 선택적 로딩, dead strip, 싱글턴 중복, 프로세스 간 비공유 확인
