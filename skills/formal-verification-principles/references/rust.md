# Rust 증명 도구 선택과 결과 감사

Rust 코드를 Verus·Kani·Creusot·Aeneas·hax로 증명할 때 읽는다. 도구 선택, 계약·하네스 작성, 결과 감사에서 확인할 것을 다룬다. 사용할 revision의 공식 문서·실제 도움말·작은 적용 실험으로 호환성을 확인한다. 아래 도구를 모두 설치하거나 같은 코드를 모두에게 검증시키라는 뜻은 아니다. 도구가 제품 코드의 구문이나 표준 메서드를 처리하지 못하면 [표현 변환 화이트리스트](rust-whitelist.md)를 읽는다.

## 도구 선택

| 도구 | 검토할 대상 | 먼저 확인할 경계 |
|---|---|---|
| Verus | 수학 정수·불변식·함수 계약으로 분해할 수 있는 산술과 자료구조 | Rust 기능·외부 라이브러리 지원, ghost 제거, 신뢰 선언, 종료 보증 |
| Kani | 실제 함수를 호출하는 하네스의 비트 연산·경계·panic·정합성 속성 | symbolic 입력 범위, unwind, 계약 합성, 지원하지 않는 UB와 동시성 |
| Creusot | Rust 계약·mutable borrow를 다루며 Why3 기반 증명이 적합한 코드 | target 의존성, 표준 계약의 범위, 종료 설정, erasure 검사 |
| Aeneas | 원본에서 추출한 함수형 모델과 증명 보조기를 활용할 코드 | 지원 Rust 부분집합, 번역기·외부 모델, 생성 결과와 원본의 연결 |
| hax | 원본에서 backend별 모델을 추출해 증명할 코드 | backend별 추출 범위와 남는 증명 의무, 다른 추출 경로와 공유하는 프런트엔드 |

도구의 일반적인 우열로 고르지 않는다. 실제 제품 소스, 목표 명제, 기존 증명 자산, 고정 버전의 지원 범위를 기준으로 고른다. 이미 프로젝트에 적합한 도구와 증명이 있으면 재사용한다. 큰 정수 곱셈·나눗셈이나 긴 파서의 비트 전개가 폭발하면 연역 증명과 보조정리를 검토하되, 도구 교체가 요구·입력 범위 축소의 근거가 되지는 않는다.

## 실제 코드와 연산 의미

- target, 정수 폭과 signedness, feature·cfg, 외부 함수 모델을 기록한다. `usize`와 layout 등의 architecture 의존성을 확인한다.
- Rust의 정수 overflow 동작과 검사 설정, `checked_*`·`wrapping_*`·`saturating_*`, cast·shift·나눗셈의 의미를 수학 명세에 연결한다. 원하는 수학 성질을 얻으려고 wrap이나 panic 경로를 숨기지 않는다.
- Verus의 exec 코드와 일반 빌드, Creusot의 ghost 제거 후 코드, Aeneas의 생성 모델이 어떤 원본에 대응하는지 확인한다. 제품과 별개로 실행 코드를 재작성하거나 생성된 실행 의미를 치환하지 않는다. 원본의 미지원 영역은 [화이트리스트](rust-whitelist.md)의 변환이 조건에 맞으면 제품 소스에 적용하고, 맞지 않으면 다른 방법으로 검증하거나 미증명으로 남긴다. Creusot의 `#[erasure(...)]` 같은 연결 검사는 해당 기능이 보장하는 범위에서 활용한다.
- 타입·borrow 검사 통과를 알고리즘 정합성 증명으로 취급하지 않는다. unsafe·FFI가 있으면 실제 증명 경계와 도구의 UB 검출 한계를 확인한다.

근거: [Rust 연산 의미](https://doc.rust-lang.org/reference/expressions/operator-expr.html#overflow), [Creusot erasure](https://guide.creusot.rs/erasure.html), [Creusot 제약](https://guide.creusot.rs/limitations.html), [Kani UB 한계](https://model-checking.github.io/kani/undefined-behaviour.html).

## Verus

- `requires`를 가정한 함수 증명과 모든 실제 호출부의 전제 성립을 구별한다. `ensures`에는 필요한 성공·실패 조건과 수학적 의미를 적는다.
- 구문 지원과 vstd의 계약 지원을 구별한다. 메서드에 명세가 있어도 목표에 필요한 사후조건이 빠져 있을 수 있다.
- `assume`, `admit`, `external_body`, `assume_specification`, `external_fn_specification` 등으로 남긴 의무를 식별한다. `external`로 검증 대상에서 빠진 함수도 확인하고 미증명으로 보고한다. 등록된 외부 계약과 자체 코드에 추가한 미증명 가정을 혼동하지 않는다.
- 검증기의 실제 대상·가정 보고를 확인한다. `--no-cheating`을 사용한다면 해당 버전에서 무엇을 거부하는지 확인하고 허용한 외부 계약과 대조한다. 거부가 없다는 사실만으로 명세의 충분함이나 전체 범위를 입증하지는 못한다. 검사를 통과시키려고 신뢰 구역을 새로 만들지 않는다(본문 3절).
- spec/proof 함수의 종료와 exec 종료를 구별한다. 기본 exec `decreases` 검사는 피호출자가 종료한다는 전제 아래의 검사다. 전체 종료를 주장하려면 호출 관계·신뢰 계약의 종료 보장까지 연결한다. 종료 검사 비활성 속성을 빠뜨리지 않는다.
- `--verify-module`·`--verify-only-module`·`--verify-function` 같은 선택 옵션은 사용할 버전의 도움말로 확인한다. 선택 실행이 출력한 `verified`·`errors` 수는 선택 범위의 수치다. 기록 방법은 [증거와 경계 감사](evidence-and-boundaries.md)의 「검증 게이트의 자체 점검」을 따른다.
- `Resource limit (rlimit) exceeded`는 미증명이다. `#[verifier::rlimit(n)]`이나 `--rlimit`으로 한도를 올리기 전에 본문 3절의 원인 구분과 원본 대조를 하고, 보조정리 분리·불필요한 전개 축소·증명 단위 분해를 검토한다. exec 함수를 나누거나 알고리즘을 고쳐 쓰는 것은 실행 코드 변경이며, 증명을 위해 하지 않는다(본문 3절).
- 두 실행을 비교하는 속성은 실제 exec 함수를 두 번 호출하는 증명 전용 exec 함수의 계약으로 검증할 수 있다. 그 함수가 일반 빌드에서 제외되는지 확인한다. 호출 대상, 둘째 호출의 초기 상태, 피호출 함수 명세의 증명, 종료 보장은 [증거와 경계 감사](evidence-and-boundaries.md)의 「두 실행을 비교하는 속성」을 따른다. ghost 이벤트 기록을 전제로 썼으면 실제 상태 변화와의 대응 증명도 확인한다.
- Verus 안내는 SMT 솔버의 비선형 이론을 쓰는 `nonlinear_arith` 모드가 예측하기 어려워 기본 설정에서 꺼져 있다고 밝힌다. 기본 동작과 모드의 이름은 사용할 버전에서 확인한다. 환의 등식은 `integer_ring`으로, 그 밖의 산술 사실은 산술 라이브러리의 보조정리나 필요한 사실만 전제로 넘긴 작은 보조정리로 분리해 증명 문맥을 줄인다. 이미 있는 산술 라이브러리의 보조정리를 먼저 찾는다. `integer_ring`처럼 별도 엔진을 쓰는 모드는 그 엔진이 실행하는 외부 도구와 신뢰 의존성을 확인해 신뢰 기반에 따로 적는다. 기존 신뢰 기반에 이미 포함된 것으로 취급하지 않는다. `nonlinear_arith`의 통과는 같은 입력에서 재현되는지 확인한다.
- 증명 작성을 에이전트에 맡겼으면 추가된 내용에서 명세(`requires`·`ensures`)와 실행 코드가 바뀌었는지를 증명 본문의 변경과 구분해 확인한다.

근거: [개요와 지원 범위](https://verus-lang.github.io/verus/guide/), [지원 기능](https://verus-lang.github.io/verus/guide/features.html), [신뢰 경계와 no-cheating](https://verus-lang.github.io/verus/guide/tcb.html), [외부 명세 가정](https://verus-lang.github.io/verus/guide/reference-assume-specification.html), [속성 목록](https://verus-lang.github.io/verus/guide/reference-attributes.html), [exec 종료 검사](https://verus-lang.github.io/verus/guide/exec_termination.html), [비선형 산술](https://verus-lang.github.io/verus/guide/nonlinear.html), [LLM을 쓴 증명 작성](https://verus-lang.github.io/verus/guide/llmforverusproof.html).

### Verus 명세를 Lean의 검증 의무로 옮기는 도구

Vermilion처럼 Verus 프런트엔드의 중간 표현에서 Lean의 검증 의무를 생성하는 도구를 검토할 때 확인한다.

- 옮겨지는 것은 소스와 명세의 의미다. 기존 solver의 풀이 결과나 증명서를 다시 검사하는 방식이 아니며, trigger 같은 solver용 지시는 Lean 쪽에서 쓰이지 않는다. 증명은 새로 써야 할 수 있다.
- 도구가 고정한 Verus fork·Rust toolchain·Lean·수학 라이브러리의 버전이 제품의 것과 맞는지, 대상 crate 전체가 그 프런트엔드를 통과하는지를 적용 전에 확인한다. 통과시키려고 소스를 고친 사본의 결과는 원본의 결과가 아니다.
- 프런트엔드의 계약 전달, 중간 표현으로의 변환, 검증 의무 생성, 생성된 의무 전체를 검사하고 실패를 전파하는 실행기가 신뢰 경계다. 의무 생성의 건전성이 증명되지 않은 도구에서는 번역을 신뢰 가정으로 보고한다. 원래의 `assume_specification`·외부 계약은 옮긴 뒤에도 가정이다.
- 기존 solver 경로와 프런트엔드를 공유하므로 두 경로의 결과가 같다는 것은 프런트엔드의 오류에 대해 독립된 확인이 아니다.
- `decreases` 없이 부분정확성만 허용한 루프의 결과를 종료 증명으로 쓰지 않는다.
- 도구 문서의 사례 성과를 인용할 때는 범위(대상 함수, 남은 `sorry`, 수정된 소스 사본이나 stub의 사용)를 확인한다.
- 합성한 결론의 보고는 [Lean 참조](lean.md)의 「다른 증명기의 결과와 합성」을 따른다.

근거: [Vermilion 개요](https://github.com/ilyasergey/vermilion/blob/7c83bbca96940538eb282a67ca923893e5aa0e06/README.md), [신뢰 경계](https://github.com/ilyasergey/vermilion/blob/7c83bbca96940538eb282a67ca923893e5aa0e06/docs/trust.md), [지원 범위](https://github.com/ilyasergey/vermilion/blob/7c83bbca96940538eb282a67ca923893e5aa0e06/docs/support.md).

## Kani

- 하네스가 실제 대상 함수를 호출하는지, `any`·`assume`·입력 생성기가 어떤 값을 허용하는지 확인한다. `assume`과 입력 생성 범위는 제품 요구나 실제 호출부가 보장하는 것으로 한정한다. 보장되지 않는 가정으로 반례를 없애지 않는다. `assume(false)`는 이후 경로를 제거한다. 필요한 조건의 도달성은 `cover`와 개별 검사 결과로 확인할 수 있다.
- 입력 길이 제한과 unwind 한도를 구별한다. unwind assertion을 통과해야 그 한도가 하네스의 실행을 충분히 덮었다고 볼 수 있다. 한도 검사를 꺼서 통과시키지 않는다. 짧은 입력의 완료 결과를 임의 길이로 확대하지 않는다.
- `proof_for_contract`로 구현의 계약을 증명하고 `stub_verified`로 그 계약을 재사용할 수 있다. 지원 상태를 확인하고, 해당 계약 하네스와 타입 인스턴스가 같은 소스에서 실제로 실행됐는지 확인한다. 사용자 스텁으로 바꿔 같은 보증을 얻었다고 하지 않는다. generic 계약은 검증한 인스턴스도 확인한다.
- 계약은 overflow·panic뿐 아니라 산술 정확성도 표현한다. 다중 워드 값의 불변식을 표현하거나 풀기 어려웠던 사례를 Kani가 overflow와 종료만 검사한다는 결론으로 일반화하지 않는다.
- loop contract는 불변식의 초기 성립·보존과 변경 메모리 범위로 반복 전개를 대신한다. 불변식의 통과만으로 종료를 주장하지 않는다. 종료는 `loop_decreases`로 따로 검사한다. 지원하는 루프 형태와 감소식의 제한·알려진 결함(정수식만 지원, 감소식이 평가되는 시점, 다차원 감소량, 중첩 루프 등)을 사용할 버전의 문서에서 확인하고, 사용할 감소식의 정상 사례와 위반 사례를 그 버전에서 실행해 본다. 알려진 결함 조건에 해당하는 결과는 그 속성의 근거로 쓰지 않는다.
- 불변식과 감소식에는 부수 효과가 없어야 한다. 도구가 이것을 검사하지 않을 수 있으므로 직접 확인한다.
- `SUCCESS` 외에 `UNREACHABLE`, `UNDETERMINED`, 미지원 경고, 제외된 검사를 읽는다. 완료·반례·미결정을 구분한다. 현재 동시성 지원 범위를 확인하며 순차 처리된 결과를 동시성 증명으로 사용하지 않는다.

근거: [하네스와 결과](https://model-checking.github.io/kani/), [검증 상태](https://model-checking.github.io/kani/verification-results.html), [공허한 가정과 cover](https://model-checking.github.io/kani/faq.html), [unwinding](https://model-checking.github.io/kani/tutorial-loop-unwinding.html), [계약](https://model-checking.github.io/kani/reference/experimental/contracts.html), [계약 API](https://model-checking.github.io/kani/crates/doc/kani/contracts/index.html), [loop contract와 제한](https://model-checking.github.io/kani/reference/experimental/loop-contracts.html), [Rust 지원 범위](https://model-checking.github.io/kani/rust-feature-support.html).

## Creusot·Aeneas·hax

- Creusot은 기본 부분정확성과 `#[check(terminates)]`의 종료 보증을 구별한다. `#[trusted]`는 구현과 명세를 가정하며 erasure 검사도 생략하므로 빈칸을 메우는 수단으로 쓰지 않는다. 표준 계약의 미보장 panic(예: `Vec` 용량 overflow)과 target 의존성도 확인한다.
- Creusot의 `#[erasure(...)]`는 ghost 제거와 제한된 정규화를 거친 뒤 원본과의 연결을 검사한다. 임의로 재작성한 프로그램에 대한 일반 동치 검사가 아니다. 연결 검사가 의무이면 crate 경계를 넘는 erasure 경고를 성공으로 넘기지 않고, 고정 버전의 오류 설정과 필요한 메타데이터를 확인한다.
- Aeneas는 실제 Rust 소스를 서로 호환되는 Charon·Aeneas·backend 조합에 입력한다. 사용할 버전의 safe Rust 부분집합·루프·generic 제한과 unsafe·동시성 지원을 확인한다. 루프 안의 `return`·`break`, 가변 참조, generic의 지원 제한을 플래그·결과 슬롯·API 변경으로 우회하지 않는다. 외부 모델의 수동 구현과 원본 의미의 대응은 별도 신뢰 경계다. 새 모델의 의미를 가정해 빠진 제품 의무를 닫지 않는다.
- 추출이 오류 없이 끝나도 대상 함수의 본문이 불투명 선언으로만 남을 수 있다. 추출 시도마다 대상 본문의 유무, 본문 없이 남은 의존성, 구체화되지 않은 호출을 확인한다. 불투명 선언에 대한 정리를 본문에 대한 정리로 세지 않는다. 생성 파일의 타입 검사 성공과 정확성 정리의 증명 성공도 구분한다.
- hax는 backend마다 추출 범위와 남는 증명 의무가 다르다. 사용할 버전의 Lean 경로가 Charon과 Aeneas를 쓰면 Aeneas 경로와 독립된 의미 검증으로 세지 않는다. 추출물의 빌드 성공만으로 panic 부재를 주장하지 않는다.
- 추출기 지원 라이브러리의 정수·배열·슬라이스·`Vec` 연산 모델은 추출기 버전마다 실제 Rust와 경계값에서 대조하고, 대조 범위와 결과를 정리의 근거와 함께 보관한다. 본문 없는 외부 선언과 구체화되지 않은 trait 호출은 이 대조에 들어가지 않으므로 따로 검토한다.
- Rust의 부호 있는 `MIN / -1`과 `MIN % -1`은 overflow 검사 설정과 무관하게 panic이다. 모델이 이런 입력에서 값을 반환하면, 그 연산에 의존하는 정리는 호출 위치에서 해당 입력의 배제를 증명해야 한다.
- 덧셈·곱셈의 overflow처럼 검사 설정에 따라 panic 또는 wrap이 되는 연산에서, 정리를 두 설정에 모두 적용하려면 정리의 입력 범위에서 그 연산에 실제로 도달하는 모든 입력에 대해 모델과 두 빌드의 값·실패 동작이 일치함을 보인다. 모델의 연산 정의(값을 반환하는 조건과 반환값)를 언어 명세의 연산 정의와 대조하고, 의미가 갈리는 입력은 실제 호출 조건에서 배제됨을 증명한다. 경계값·표본 실행의 대조는 보조 근거다. 그 연산이 실패한다는 정리는 overflow 검사를 켠 빌드에만 적용된다. 명제에는 프로파일 이름이 아니라 실제 overflow 검사 설정을 적는다.
- 추출 모델의 `str`은 Rust의 UTF-8 조건을 벗어난 값을, `str`·슬라이스·`Vec`은 크기 한도를 벗어난 값을 포함할 수 있다. 모델이 표현하지 않는 상태(용량·주소·별칭 등)는 타입과 추출기 버전에 따라 다르므로 사용할 버전에서 확인한다. 모델의 반례가 Rust 값으로 존재하는지 확인한다. 존재하지 않으면 본문 2절에 따라 필요한 언어 불변식을 전제로 명시한 명제를 따로 둔다.
- 추출 모델의 정리를 Lean 등의 증명 보조기에서 증명하면 [Lean 참조](lean.md)의 연결·전술·공리 감사를 따른다. 추출기 지원 라이브러리의 전용 전술과 문서 예제도 사용할 설치본에서 구문과 추가되는 공리를 확인한다.

근거: [Creusot 시작](https://guide.creusot.rs/), [종료](https://guide.creusot.rs/termination.html), [trusted](https://guide.creusot.rs/trusted.html), [Aeneas 지원 범위와 외부 모델](https://github.com/AeneasVerif/aeneas), [hax](https://github.com/pereq-dev/hax), [hax Lean 경로](https://pereq.dev/hax/manual/lean/quick_start/).
