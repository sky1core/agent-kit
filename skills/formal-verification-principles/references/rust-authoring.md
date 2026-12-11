# 증명 대상 Rust 코드의 작성 지침과 경고 린트

증명 대상이 될 Rust 코드를 새로 쓸 때, 그리고 증명 도구가 처리하지 못하는 표현을 경고하는 린트를 프로젝트에 넣을 때 읽는다. 증명 편의로 기존 코드를 바꿀 권한은 [표현 변환 화이트리스트](rust-whitelist.md)에 등록된 변환에만 있다. 이 문서는 그 권한을 넓히지 않는다.

## 새 코드의 표현 선택

새 코드에서는 제품 품질이 같은 선택지 가운데 고정한 증명 도구가 지원하는 단순한 표현을 고를 수 있다. 메서드를 모두 풀어 쓰거나 제품 구조를 검증기의 형태에 맞추라는 뜻이 아니다. 화이트리스트의 허용 형태를 먼저 참고하고, 아래 표는 새로 쓸 때의 선택 기준으로만 쓴다.

| 상황 | 선택 기준 |
|---|---|
| 이미 계산된 `Copy` 값의 조건부 `Option` | `if c { Some(v) } else { None }` |
| `Option`의 참·거짓 판정 | `is_some_and` 대신 명시적 `match`를 쓸 수 있다. `is_none_or`에 대응하는 `match`는 `None` 갈래가 `true`다. |
| 기본값이 단순 상수인 `Option` 분기 | 처음부터 `match o { Some(x) => E, None => 0 }`로 쓸 수 있다. 기존의 `map_or` 코드를 이 형태로 바꾸지는 않는다. |
| 함수 인자의 패턴 | `Copy` tuple을 평범한 인자로 받아 첫 `let`에서 분해하는 형태를 고려한다. |
| 쓰지 않는 클로저 인자 | 도구가 이름 없는 인자를 처리하지 못하면 `Copy` 인자에 한해 `\|_unused\|` 형태를 고려한다. `Copy`가 아닌 인자는 이름을 붙이면 소멸 시점이 달라질 수 있다. |
| 정수 연산 | 요구가 정한 checked·wrapping·saturating 의미를 그대로 고른다. 증명 편의로 다른 overflow 정책을 고르지 않는다. |
| 반복과 callback | 도구가 지원하는 표준 표현을 쓴다. 지원되지 않는다는 이유로 수동 카운터나 context 인자를 설계에 넣지 않는다. 지원되는 표준 표현이 없으면 제품 품질로 고른 표현을 쓰고, 그 부분은 다른 증명 경로를 찾거나 미증명으로 남긴다. |

`map_or`의 기본값도 즉시 평가된다. `None` 갈래로 임의의 계산식을 옮기는 일반 치환으로 넓히지 않는다.

근거: [Option::map_or](https://doc.rust-lang.org/std/option/enum.Option.html#method.map_or), [Option::is_none_or](https://doc.rust-lang.org/std/option/enum.Option.html#method.is_none_or).

## 경고 린트

### 역할과 수단

린트는 검토할 표현을 찾아 경고한다. 경고는 구현 결함, 증명 불가능, 변경 승인 중 어느 것도 뜻하지 않는다. 자동 수정은 두지 않는다.

| 대상 | 수단 | 확인하지 못하는 것 |
|---|---|---|
| 특정 함수·메서드 | Clippy `disallowed_methods` | 변환 뒤의 평가·이동·Drop 동치 |
| 특정 매크로·타입·필드 | Clippy `disallowed_macros`·`disallowed_types`·`disallowed_fields` | 의미 보존과 최종 명세 |
| 분해 대입·let-chain 같은 구문 | ast-grep 구문 규칙 | 실제 타입, 이름 해석, `Copy`·Drop |
| 타입이나 실제 호출 정의가 필요한 규칙 | rustc 사용자 정의 lint 또는 Dylint | 일반적인 프로그램 동치 |

- 프로젝트가 실제로 쓰는 도구와 버전에서 장애를 확인한 항목만 경고 목록에 등록한다. 모든 Rust 프로젝트에 같은 목록을 적용하지 않는다.
- 아래 설정은 공식 형식에 따른 예시다. 도입하는 프로젝트의 고정 툴체인에서 메서드 경로의 해석과 경고 발생을 확인한다.

### 메서드 경고 설정

워크스페이스 루트의 `Cargo.toml`:

```toml
[workspace.lints.clippy]
disallowed_methods = "warn"
```

설정을 상속할 각 패키지의 `Cargo.toml`:

```toml
[lints]
workspace = true
```

루트의 `clippy.toml`:

```toml
disallowed-methods = [
  { path = "core::cmp::Ordering::is_lt", reason = "형식증명 도구 지원을 확인한다. 변환 시 R4의 타입·평가·빌드 조건을 적용한다." },
]
```

실행:

```sh
cargo clippy --workspace --all-targets
```

- 메서드 경로는 추측해서 등록하지 않는다. `bool::then_some` 같은 primitive 메서드도 고정 툴체인에서 경로가 해석되고 경고가 나는 것을 확인한 뒤 추가한다.
- 워크스페이스 설정은 각 멤버가 상속해야 적용된다. 단일 패키지는 `[lints.clippy]`를 쓸 수 있다.
- `replacement` 필드를 임의의 Rust 표현식을 넣는 자동 수정 수단으로 쓰지 않는다. 잘못된 경로를 숨기는 `allow-invalid = true`도 기본으로 넣지 않는다.

근거: [Clippy 설정](https://doc.rust-lang.org/clippy/lint_configuration.html#disallowed-methods), [Cargo workspace lint 상속](https://doc.rust-lang.org/cargo/reference/workspaces.html#the-lints-table).

### `-D warnings`를 쓰는 CI와 함께 쓸 때

CI가 `-D warnings`를 쓰는데 새 규칙은 경고로 유지해야 하면 해당 lint에만 `--force-warn`을 적용할 수 있다.

```sh
cargo clippy --workspace --all-targets -- \
  -D warnings \
  --force-warn clippy::disallowed_methods
```

- 이 옵션은 `disallowed-methods` 목록 전체에 적용된다. 같은 lint로 이미 오류 처리하던 항목이 있으면 이 옵션으로 수준을 낮추지 않는다. 기존 검사는 그대로 두고 새 경고는 별도 설정·실행이나 별도 lint로 분리한다.
- `--force-warn`은 해당 lint의 국소 `allow`·`expect`로도 경고가 숨겨지지 않게 한다. 그 lint 전체를 항상 경고로 표시해야 할 때 쓴다.
- 전체 warnings의 수준을 낮추는 설정으로 대신하지 않는다.

근거: [rustc lint levels](https://doc.rust-lang.org/rustc/lints/levels.html#force-warn).

### 구문 경고 규칙

분해 대입은 메서드 호출이 아니므로 `disallowed_methods`로 찾을 수 없다. 다음은 두 요소 tuple의 분해 대입을 찾는 ast-grep 규칙이다.

`rust-proof-tuple-assignment.yml`:

```yaml
id: rust-proof-tuple-assignment
language: Rust
severity: warning
message: 분해 대입의 도구 지원을 확인한다. 변환 시 R8의 평가 순서·대입 대상·Copy 조건을 적용한다.
rule:
  pattern:
    context: "fn sample() { ($A, $B) = $RHS; }"
    selector: assignment_expression
```

실행:

```sh
ast-grep scan --rule rust-proof-tuple-assignment.yml
```

- `fix`를 두지 않는다.
- `let (a, b) = e` 선언까지 경고하려는 규칙이 아니다. 규칙을 넣을 때 탐지해야 하는 분해 대입과 탐지하면 안 되는 `let` 선언을 고정 버전에서 확인한다.
- ast-grep은 구문만 본다. 타입이나 소유권까지 판정해야 하는 필요가 반복될 때만 Dylint 등으로 확장한다.

근거: [ast-grep pattern object](https://ast-grep.github.io/guide/rule-config/atomic-rule.html#pattern-object), [warning 규칙](https://ast-grep.github.io/guide/project/lint-rule), [분석 한계](https://ast-grep.github.io/advanced/faq.html), [Dylint](https://trailofbits.github.io/dylint/).

### Clippy 스타일 제안과 충돌할 때

| lint | 충돌하는 제안 |
|---|---|
| `if_then_some_else_none` | `if`/`else`를 `then`·`then_some`으로 바꾸라는 제안 |
| `explicit_iter_loop` | `iter()`·`iter_mut()`를 참조에 대한 암묵적 반복으로 바꾸라는 제안 |
| `map_clone` | 복사하는 `map`을 `copied`·`cloned`로 바꾸라는 제안 |
| `manual_filter` | 수동 `Option` 분기를 `filter`로 바꾸라는 제안 |

- 화이트리스트로 적용했거나 위 선택 기준으로 고른 표현과 실제로 충돌한 개별 lint만, 이유를 적어 필요한 범위에서 조정한다. `clippy::all`이나 style 그룹 전체를 끄지 않는다.
- lint의 제안을 따라 도구가 지원하지 않는 형태로 되돌리지 않는다.
- 도구가 원래 표현을 지원하게 되면 재현 사례로 확인한 뒤 경고의 필요성을 다시 검토한다. 경고 목록을 없애는 것이 기존 제품 코드를 일괄 재작성한다는 뜻은 아니다.

근거: [Clippy lint 목록](https://rust-lang.github.io/rust-clippy/master/index.html).
