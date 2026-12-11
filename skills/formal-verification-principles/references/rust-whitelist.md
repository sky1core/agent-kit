# Rust 표현 변환 화이트리스트

고정한 증명 도구가 제품 Rust 코드의 구문이나 표준 메서드를 처리하지 못해 증명이 막혔을 때, 그리고 증명을 위한 Rust 코드 변경을 검토·리뷰할 때 읽는다. 본문 3절의 제품 코드 변경 금지에 대한 유일한 예외를 정한다. 누가 적용하고 누가 목록을 고치는지는 본문 3절이 정하고, 이 문서는 적용할 때 확인할 것을 정한다.

## 찾아보기

원래 표현으로 항목을 찾는다. 표에 없는 표현은 목록 밖이다. 허용 항목은 아래 공통 적용 조건과 해당 행의 조건을 모두 충족할 때만 적용한다.

| 원래 표현 | ID | 판정 |
|---|---|---|
| `bool::then_some` | R1 | 조건부 허용 |
| `bit_width` | R2 | 조건부 허용 |
| `for x in &mut s`, 가변 슬라이스 참조 `s`에 대한 `for x in s` | R3 | 조건부 허용 |
| `Ordering::is_lt` 등 `is_*` | R4 | 조건부 허용 |
| `carrying_mul_add` | R5 | 제외 |
| `carrying_add`·`borrowing_sub` | R6 | 제외 |
| `overflowing_add`·`overflowing_sub` | R7 | 조건부 허용 |
| 분해 대입 `(p, q) = e` | R8 | 조건부 허용 |
| `for ... in it.rev()` | R9 | 제외 |
| `unsigned_abs` | R10 | 조건부 허용 |
| `abs_diff` | R11 | 조건부 허용 |
| `Option::is_some_and` | R12 | 조건부 허용 |
| `Ordering::reverse` | R13 | 조건부 허용 |
| `debug_assert_eq!` | R14 | 제외 |
| `wrapping_neg` | R15 | 조건부 허용 |
| `Option::map_or` | R16 | 제외 |
| `Option::filter` | R17 | 조건부 허용 |
| `div_ceil` | R18 | 조건부 허용 |
| 함수 인자의 tuple 패턴 | R19 | 조건부 허용 |
| `if c && let P = e` | R20 | 조건부 허용 |
| 배열 값 반복 | R21 | 제외 |
| `slice::swap` | R22 | 조건부 허용 |
| 배열 패턴 `let [a, b, ..] = x` | R23 | 조건부 허용 |
| `iter().copied().zip(...)` | R24 | 조건부 허용 |
| `.zip(&mut s)` | R25 | 조건부 허용 |
| `enumerate` | R26 | 제외 |
| 클로저의 가변 캡처 | R27 | 제외 |
| `iter().rev().cmp(...)` | W4 | 제외 |
| `rposition` + `map_or` | W5 | 제외 |

## 적용 원칙

- 허용 단위는 표현과 타입·문맥 조건이다. 파일·함수 이름이나 줄 번호는 허용 단위가 아니다. 적용 위치는 증거의 추적 정보로만 기록한다.
- 목록에 있다는 것은 변환이 허용되는 범위를 뜻한다. 도구 장애의 확인, 변환 뒤의 증명 가능성, 빌드 비교는 적용하는 프로젝트의 고정 도구·타깃에서 따로 한다.
- 목록 추가를 요청할 때는 변경 전·후의 정확한 형태, 의미가 같아지는 조건, 평가 순서·소유권·부수 효과·소멸 시점의 보존 조건, 적용할 도구와 버전, 동치와 성능의 검증 기준을 갖춘다. 조건 완화와 제외한 변환의 적용도 같은 내용을 갖춰 요청한다.
- 항목 ID는 고정 식별자이며 번호가 연속하지 않는다.

## 근거의 종류

- Rust 공식 문서는 연산·평가·소유권·수명의 의미에 대한 근거다.
- 검증기의 공식 문서는 도구 기능, 지원 범위, 신뢰 경계에 대한 근거다.
- 프로젝트의 측정은 특정 소스·버전·빌드에서 얻은 결과다.
- 이 목록의 허용 범위, 조건, 제외는 위 근거를 종합한 정책이다. 공식 문서에 실린 목록이 아니다.
- 문서의 최신 버전과 제품의 고정 툴체인은 다를 수 있다. 최신 문서에 기능이 있다는 사실로 고정 툴체인의 지원을 단정하지 않는다.

## 공통 적용 조건

| 확인 항목 | 적용 조건 |
|---|---|
| 정확한 형태 | 목록에 있는 변경 전·후 형태와 일치한다. 비슷한 메서드, 더 넓은 타입, 다른 반복자 조합으로 넓히지 않는다. |
| 실제 도구 장애 | 고정한 도구의 최소 사례로 원래 표현이 막히는 이유를 확인한다. 구문 지원, 라이브러리 명세의 존재, 목표 계약의 증명 가능성을 구분한다. 이미 지원되는 표현은 바꾸지 않는다. |
| 실제 개선 | 변경 후 형태로 필요한 증명 의무가 처리됨을 확인한다. 구문 분석만 통과하는 변환은 채택하지 않는다. |
| 값과 타입 | 반환값, 정수 폭, signedness, tuple 순서, 오류·panic 조건을 보존한다. |
| 평가 | 부수 효과가 있는 계산의 횟수·순서와 eager/lazy 평가를 보존한다. 변환식에 여러 번 나오는 피연산자는 이미 평가된 지역값이어야 한다. |
| 소유권과 수명 | 이동, 차용, 임시값, Drop과 자원 해제 시점을 보존한다. “사용자 정의 Drop이 없다”는 사실만으로 충족됐다고 판단하지 않는다. |
| 제어 흐름 | 원래 callback의 호출 횟수와 조건을 유지한다. 클로저 본문을 옮길 때 `return`·`?` 등의 대상이 바뀌지 않아야 한다. |
| 적용 전제 | 항목의 조건은 기존 타입·계약·실제 호출부가 이미 보장해야 한다. 변환을 적용하려고 제품의 전제를 강화하거나 검사를 새로 넣지 않는다. 항목의 형태에 맞추려고 제품 코드를 먼저 고치는 것(예: 계산식을 지역 변수로 꺼내기)도 목록 밖의 변경이다. |
| 제품 구조 | 알고리즘, 반복 방향·탐색 방식, 함수 인터페이스, 상태 표현을 유지한다. 허용된 작은 변환들을 합친 결과도 검토한다. |
| 빌드와 성능 | 지정한 제품 타깃·feature·프로필에서 비교한다. 작은 독립 함수의 결과를 크레이트 전체나 다른 아키텍처로 일반화하지 않는다. 무엇을 통과로 볼지는 프로젝트의 기준을 따르며, 에이전트가 기준을 정하거나 완화하지 않는다. |
| 신뢰 | 새 외부 계약이나 미검증 가정이 생기지 않아야 한다. |
| 원본 연결 | 증명 입력과 실제 제품 소스가 대응하고, ghost를 제거한 실행 코드와 호출 대상이 제품과 일치해야 한다. 증명은 변환을 적용한 실제 제품 소스에 실행한다. |

## 기계어 비교의 기록

기계어 동일성을 적용 기준으로 쓰는 프로젝트에서는 다음을 지킨다.

- **바이트 동일**, **정규화 후 동일**, **다름**, **미측정**을 따로 기록한다.
- 프로젝트의 동일성 기준을 충족한 것으로 기록된 변환만 적용한다. 다름과 미측정은 충족이 아니다. 정규화 후 동일을 충족으로 볼지는 프로젝트의 기준을 따른다.
- 라벨·심볼 이름이나 panic 위치 메타데이터를 정규화했으면 무엇을 제거했는지 밝힌다. panic 위치 차이를 무시한 비교는 진단 동작까지 같다는 증거가 아니다.
- 레지스터 배치, 명령 선택·순서, 명령 개수가 달라지면 “동일”로 기록하지 않는다. 명령 수가 줄었다는 것만으로 성능 개선을 주장하지 않는다.
- 기계어는 다르지만 성능은 허용할 수 있다는 판단은 별도의 성능 판단이다. 동일성 기준을 에이전트가 완화하지 않는다.
- 여러 변환을 함께 적용해 측정한 결과를 그중 한 변환만의 근거로 쓰지 않는다.
- 변환마다 새 대형 테스트를 만들 필요는 없다. 같은 규칙·타입·설정에서 유효한 증거를 재사용하고, 실제 변경으로 남은 위험과 필수 게이트를 확인한다.

## 허용하는 표현 변환

각 행은 공통 적용 조건과 함께 읽는다. 허용 표현이 원래 표현에 없던 이름을 새로 들이면(`let s`, `let q`, `let t` 등) 그 이름은 자리표시자다. 적용할 때는 그 스코프에서 쓰이는 다른 이름과 겹치지 않는 이름으로 바꾼다. `U`는 `u8`·`u16`·`u32`·`u64`·`u128` 중 하나의 구체 타입, `I`는 같은 폭의 부호 있는 타입이다. `usize`·`isize`는 타깃에 따라 폭이 달라지므로 포함하지 않는다. 타입마다 도구 지원을 따로 확인한다. 이 표는 새 제네릭 API를 만들라는 뜻이 아니다.

### 단순 값과 정수식

| ID | 원래 표현 → 허용 표현 | 항목별 조건 |
|---|---|---|
| R1 | `c.then_some(v)` → `if c { Some(v) } else { None }` | `c`는 이미 평가된 `bool`이다. `v`는 이미 평가된 `Copy` 지역값이나 단순 상수다. 함수 호출·할당·자원 생성·panic 가능한 계산식이 `v` 자리에 있으면 제외한다. `then_some`은 인자를 즉시 평가하므로, 그런 식을 `if` 안으로 옮기면 조건이 거짓일 때 실행되던 계산이 사라진다. |
| R2 | `x.bit_width()` → `U::BITS - x.leading_zeros()` | 같은 부호 없는 타입이다. `x`를 한 번 평가하고 반환 타입 `u32`를 유지한다. `0`도 포함한다. `leading_zeros`의 도구 지원은 타입별로 확인한다. |
| R4 | `Ordering::is_*` → 아래 표의 열거값 판정 | 실제 타입이 표준 `Ordering`이다. 비교 결과를 구하는 식을 중복 실행하지 않는다. |
| R7 | `a.overflowing_add(b)` → `{ let s = a.wrapping_add(b); (s, s < a) }`<br>`a.overflowing_sub(b)` → `(a.wrapping_sub(b), a < b)` | `a`, `b`는 타입 `U`의 이미 평가된 지역값이다. 부호 있는 정수에는 적용하지 않는다. |
| R10 | `x.unsigned_abs()` → `if x < 0 { (0 as U).wrapping_sub(x as U) } else { x as U }` | `x: I`와 결과 `U`의 폭이 같다. `x`는 지역값이다. `MIN`을 포함한다. `abs() as U`로 바꾸지 않는다. |
| R11 | `a.abs_diff(b)` → `if a < b { (b as U).wrapping_sub(a as U) } else { (a as U).wrapping_sub(b as U) }` | `a`, `b`는 타입 `I`의 지역값이다. 부호 있는 비교를 한 뒤 같은 폭의 unsigned wrapping 차를 계산한다. |
| R13 | `o.reverse()` → `match o { Ordering::Less => Ordering::Greater, Ordering::Equal => Ordering::Equal, Ordering::Greater => Ordering::Less }` | 표준 `Ordering`에 한정한다. `o`를 한 번 평가한다. |
| R15 | `x.wrapping_neg()` → `(0 as T).wrapping_sub(x)` | `T`는 `x`와 같은 구체 고정폭 정수 타입이다. 부호 있는 `MIN`에서도 wrapping 의미를 유지한다. |
| R18 | `a.div_ceil(b)` → `{ let q = a / b; if a % b > 0 { q + 1 } else { q } }` | `a`, `b`는 타입 `U`의 지역값이다. `b > 0`이 기존 계약·호출부에서 보장되는 문맥에 한정한다. 나머지가 있을 때 `q + 1`의 범위 의무를 증명한다. 부호 있는 정수와 `(a + b - 1) / b` 형태는 제외한다. |

R4의 허용 형태는 다음과 같다. `Ordering`은 표준 열거형이다.

| 원래 표현 | 허용 표현 |
|---|---|
| `o.is_lt()` | `matches!(o, Ordering::Less)` 또는 `o == Ordering::Less` |
| `o.is_ge()` | `!matches!(o, Ordering::Less)` 또는 `o != Ordering::Less` |
| `o.is_eq()` | `matches!(o, Ordering::Equal)` 또는 `o == Ordering::Equal` |
| `o.is_ne()` | `!matches!(o, Ordering::Equal)` 또는 `o != Ordering::Equal` |
| `o.is_gt()` | `matches!(o, Ordering::Greater)` 또는 `o == Ordering::Greater` |
| `o.is_le()` | `!matches!(o, Ordering::Greater)` 또는 `o != Ordering::Greater` |

의미 근거: [bool::then_some](https://doc.rust-lang.org/std/primitive.bool.html#method.then_some), [Ordering](https://doc.rust-lang.org/std/cmp/enum.Ordering.html), [unsigned 정수 연산](https://doc.rust-lang.org/std/primitive.u64.html), [signed 정수 연산](https://doc.rust-lang.org/std/primitive.i64.html).

### 패턴과 지역 바인딩

| ID | 원래 표현 → 허용 표현 | 항목별 조건 |
|---|---|---|
| R8 | `(p, q) = e;` → `{ let (x, y) = e; p = x; q = y; }` | 새 이름을 쓰고, 우변을 한 번 먼저 평가한 뒤 원래 순서로 대입한다. `Copy` 값이고, 대입 대상이 단순 지역 변수이거나 이미 평가된 단순 역참조(예: 지역 변수 `r: &mut u64`에 대한 `*r`)인 경우에 한정한다. 블록을 유지한다. |
| R19 | `fn f((a, b): (T, U)) { B }` → `fn f(p: (T, U)) { let (a, b) = p; B }` | `T`, `U`는 `Copy`다. 새 이름 `p`를 쓰고 같은 바인딩을 유지한다. 함수 타입·인자 수·가시성·속성을 유지한다. 기존 계약이 패턴의 이름에 의존하면 계약의 대응도 확인한다. |
| R20 | `if c && let P = e { B }` → `if c { if let P = e { B } }` | `else`가 없는 이 형태에 한정한다. `c`는 지역 `bool`, `e`는 이미 평가된 `Copy` 값이다. 패턴 바인딩과 임시값 수명을 유지한다. 다른 let-chain으로 일반화하지 않는다. |
| R23 | `let [a, b, ..] = x;` → `let a = x[0]; let b = x[1];` | `x: [T; N]`, 고정된 `N >= 2`, `T: Copy`, 지역값이다. 참조 패턴, 동적 슬라이스, 비Copy 이동에는 적용하지 않는다. |

근거는 Rust의 구조 분해 대입 desugaring과 임시값 수명 규칙이다. 블록을 없애거나 임시 변수를 바깥 스코프로 꺼내는 변형은 이 규칙에 포함되지 않는다.

의미 근거: [구조 분해 대입](https://doc.rust-lang.org/reference/expressions/operator-expr.html#destructuring-assignments), [Drop과 임시값 수명](https://doc.rust-lang.org/reference/destructors.html#temporary-scopes), [if와 let-chain](https://doc.rust-lang.org/reference/expressions/if-expr.html).

### Option 분기

| ID | 원래 표현 → 허용 표현 | 항목별 조건 |
|---|---|---|
| R12 | `o.is_some_and(\|x\| E)` → `match o { Some(x) => E, None => false }` | `o: Option<T>`, `T: Copy`다. 클로저 리터럴이며, 캡처가 없거나 `Copy` 값을 읽기만 하는 캡처에 한정한다. 본문을 옮기면서 `return`·`?`·`await`의 대상이나 평가·소멸 의미가 달라지면 제외한다. |
| R17 | `o.filter(\|x\| P)` → `match o { Some(v) if { let x = &v; P } => Some(v), _ => None }` | `T: Copy`이고 `v`는 새 이름이다. 원래 predicate의 인자 `x: &T`를 그대로 유지한다. `Some(x) if P`로 단순 치환하지 않는다. 캡처와 제어 흐름의 조건은 R12와 같다. 도구 지원과 기계어 비교는 이 형태로 확인하며, 단순 치환 형태에서 얻은 결과를 재사용하지 않는다. |

이동 캡처, 가변 캡처, 임의의 함수값으로 넓히지 않는다.

의미 근거: [Option::is_some_and](https://doc.rust-lang.org/std/option/enum.Option.html#method.is_some_and), [Option::filter](https://doc.rust-lang.org/std/option/enum.Option.html#method.filter), [클로저와 캡처](https://doc.rust-lang.org/reference/expressions/closure-expr.html).

### 표준 컬렉션

| ID | 원래 표현 → 허용 표현 | 항목별 조건 |
|---|---|---|
| R3 | `for x in &mut s { B }` 또는 가변 슬라이스 참조 `s`에 대한 `for x in s { B }` → `for x in s.iter_mut() { B }` | 표준 슬라이스·배열·`Vec`의 가변 참조 반복이다. 같은 `for` 본문·방향·차용 대상을 유지한다. 사용자 정의 `IntoIterator`는 제외한다. |
| R22 | `s.swap(i, j)` → `{ let t = s[i]; s[i] = s[j]; s[j] = t; }` | 표준 슬라이스, `T: Copy`, 이미 평가된 `s`·`i`·`j`다. 두 인덱스의 유효성을 기존 계약과 실제 호출부가 보장해야 한다. `i == j`를 포함한다. 범위 밖 인덱스에서의 panic이 같다고 일반화하지 않는다. |
| R24 | `a.iter().copied().zip(B)` → `a.iter().zip(B).map(\|p\| (*p.0, p.1))` | `a`는 표준 슬라이스·배열이고 원소가 `Copy`다. `B`는 표준 슬라이스의 `Iter`·`IterMut`에 한정한다. 같은 소비 문맥과 짝짓기를 유지한다. 사용자 정의 반복자와, API에 드러나는 반복자 타입이 바뀌는 경우는 제외한다. 결과를 역방향으로 소비하면 원래 `zip`의 길이 처리, 남는 원소, 역방향 짝짓기까지 확인한다. 일반적인 `copied()` → `map` 변환을 허용한 것이 아니다. |
| R25 | `.zip(&mut s)` → `.zip(s.iter_mut())` | 표준 가변 슬라이스·배열에서 `IntoIterator`와 `iter_mut`이 대응하는 경우에 한정한다. 차용 대상과 평가 순서를 유지한다. |

의미 근거: [Iterator::zip](https://doc.rust-lang.org/std/iter/trait.Iterator.html#method.zip), [slice::iter_mut](https://doc.rust-lang.org/std/primitive.slice.html#method.iter_mut), [slice::swap](https://doc.rust-lang.org/std/primitive.slice.html#method.swap).

## 목록에서 제외한 변환

다음 변환은 적용하지 않는다. 일부는 의미를 보존할 수 있어도 기계어 동일성이 보장되지 않고, 일부는 진단이나 제품 구조를 바꾼다. 제외는 특정 빌드의 측정 결과에 따라 달라지지 않는다. 어떤 빌드에서 기계어가 같게 나와도 적용하지 않으며, 그 결과는 목록 변경을 요청할 때의 근거로만 쓴다. 제외했다는 것은 원래 코드가 잘못됐다는 판정이 아니다. 증명 편의로 그 코드를 바꿀 권한이 없다는 뜻이다.

| ID | 변환 | 제외 이유 |
|---|---|---|
| R5 | `u64::carrying_mul_add` → `u128` 곱셈·덧셈과 상·하위 워드 분리 | 수학적 관계는 제품 코드를 바꾸지 않고 따로 증명할 수 있다. 풀어 쓴 형태는 기계어 동일성이 보장되지 않는다. |
| R6 | `carrying_add`·`borrowing_sub` → wrapping 연산과 비교 | 기계어 동일성이 타깃에 따라 달라질 수 있어 보장되지 않는다. 같은 기계어를 얻으려고 계산식을 중복하는 변형도 허용하지 않는다. |
| R9 | `for ... in it.rev()` → `while let ... = it.next_back()` | `for`를 `while`로 바꾸어 반복 표현과 반복자의 수명 범위가 달라진다. |
| R14 | `debug_assert_eq!(a, b)` → `debug_assert!(a == b)` | 실패할 때의 debug 진단이 달라진다. release에서 코드가 사라지는 것도 `debug-assertions=false` 설정에 한정된다. |
| R16 | `map_or` → `match` | 즉시 평가되는 기본값과 클로저 환경에 대한 조건이 필요하다. 기계어 동일성도 보장되지 않는다. |
| R21 | 배열 값 반복 → 빌린 반복과 `map` | 반복자 타입과 차용 구조가 바뀐다. 기계어 동일성도 보장되지 않는다. |
| R26 | `enumerate` → 수동 카운터 | 반복 상태와 증가 연산을 제품 본문으로 옮긴다. 기계어 동일성도 타깃에 따라 달라질 수 있다. `let count = 0`만으로는 카운터의 타입이 `usize`로 정해지지도 않는다. |
| R27 | 가변 캡처 → 명시적 state·context 인자 | 함수 시그니처·제네릭·호출부를 바꾸고 쓰지 않는 인자를 들인다. 기계어가 같아도 표현 변환의 범위를 벗어난다. |
| W4 | `iter().rev().cmp(...)` → 역순 인덱스 `while` | 표준 반복자 비교를 제품의 수동 루프로 다시 구현한다. 기계어 동일성도 보장되지 않는다. |
| W5 | `rposition` + `map_or` → 뒤에서 0을 건너뛰는 `while` | 탐색 루프와 상태를 제품에 다시 구현한다. 기계어 동일성도 보장되지 않는다. |

다음도 허용 규칙이 없다.

- 일반적인 `copied()` → `map(|x| *x)`. R24와 다른 변환이며 기계어 동일성이 보장되지 않는다.
- 부동소수의 `-x` → `Neg::neg(x)`. 구문만 처리되고 필요한 계약의 전제는 남으므로 실제 개선이 아니다.
- `mem::swap`·`mem::replace`의 전개, `pow`·`count_ones`·`isqrt` 등의 재구현, 조기 `return` 제거, 재귀 타입이나 `Arc`의 교체.
- 다른 언어의 코드(본문 3절).

## 적용 기록

변환을 적용할 때마다 [증거와 경계 감사](evidence-and-boundaries.md)의 「검증 기록과 보고 용어」 양식으로 기록한다.
