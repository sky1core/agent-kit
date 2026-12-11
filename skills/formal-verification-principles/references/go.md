# Go 증명 도구 선택과 결과 감사

Go 코드를 증명할 때 읽는다. 사용할 revision의 지원 기능·실제 옵션·입력 경로로 적용 가능성을 확인한다. 특정 도구에 맞추려고 제품의 입력·기능을 임의로 제한하지 않는다.

## 도구 선택

| 도구 | 검토할 대상 | 먼저 확인할 경계 |
|---|---|---|
| Gobra | Go 함수 계약·루프 불변식, 공유 메모리·goroutine·channel의 permission과 정합성 | 실제 `.go`와의 연결, Viper로의 번역, overflow 설정, int 폭, trusted 함수, 부분정확성과 종료 |
| Goose / Perennial | 원본 Go에서 변환한 모델을 이용한 자료구조·동시성·시스템 증명 | 지원 Go 부분집합, 번역기·언어 의미·외부 환경 모델, proof assistant와 최종 정리의 의존성 |

현재 사용하는 저장소·브랜치·증명 언어를 공식 자료로 확인한다. 도구의 넓은 분야 설명이 특정 코드·architecture·외부 시스템까지 검증한다는 보장은 아니다.

근거: [Gobra](https://github.com/viperproject/gobra), [Gobra 튜토리얼](https://github.com/viperproject/gobra/blob/master/docs/tutorial.md), [Perennial](https://github.com/mit-pdos/perennial), [Goose](https://github.com/mit-pdos/perennial/tree/lean/goose).

## 적용 한계의 확인

도구를 정하기 전에 사용할 고정 버전과 실제 대상 패키지로 아래를 확인하고 결과를 남긴다. 도구의 상태는 버전마다 다르므로 이전 확인 결과를 다른 버전에 그대로 쓰지 않는다.

- **검증기의 판정:** 증명 입력이 쓰는 언어 기능(인터페이스 대입, 패키지 경계를 넘는 인터페이스 호출, closure, 종료성 등)마다 작은 프로그램 한 쌍으로 확인한다. 실제 증명과 같은 옵션에서 계약을 지키는 프로그램은 통과하고, 계약을 위반하는 변형은 그 계약 위반을 이유로 실패해야 한다. 구문 미지원·내부 오류·시간 초과로 인한 실패는 위반을 검출한 것으로 세지 않는다. 위반이 검출되지 않는 기능을 증명 입력이 쓰면 그 기능에 의존하는 결과는 증명으로 세지 않는다. 쓰지 않으면 쓰지 않음을 확인한 근거를 남긴다.
- **번역의 완결:** 번역 경로에는 실제 패키지를 그대로 넣는다. 번역 오류가 있으면 그 패키지는 번역되지 않은 것이다. 오류를 무시하는 옵션으로 만든 출력을 번역 결과로 세지 않는다. 번역된 출력이 증명 보조기에 적재되는지도 따로 확인한다.
- **표준 라이브러리:** 대상이 호출하는 `math/big`·`math/bits`·`strconv`·`strings` 등의 함수마다 그 경로가 명세나 모델을 제공하는지 확인한다. 제공되지 않는 함수의 계약을 직접 써서 신뢰 선언으로 두지 않는다(본문 3절). 그 함수에 의존하는 의무는 미증명으로 남기거나, 계약을 정리의 명시적 전제로 둔 조건부 증명으로 보고한다. 이미 있는 신뢰 선언은 그 수와 범위를 증명 범위와 함께 보고한다.
- **모델과 Go 의미의 차이:** 도구 문서가 Go 의미와 다르다고 밝힌 항목(map 순회, defer·panic, nil 호출, 평가 순서 등)을 대상 코드가 쓰는 구문과 대조한다. 모델은 값을 반환하는데 실제 코드는 실패하거나 다른 값을 내는 연산에 정리가 의존하면, 실제 호출에서 그 입력이 배제됨을 증명한다. 그 밖의 의미 차이는 목표 속성에 미치는 영향을 확인한다. 모델의 정리는 증명했지만 실제 코드와 잇는 의무가 남았으면 모델에서 증명한 속성과 남은 의무를 보고하고, 실제 Go 코드의 증명으로 세지 않는다.
- **증명 기반:** 그 경로의 증명이 프로그램 논리 위의 명세인지, 수학 라이브러리를 쓸 수 있는지 확인한다. 산술 정리를 다른 곳에서 증명해 가져오면 [Lean 참조](lean.md)의 「다른 증명기의 결과와 합성」을 따른다.
- **직접 쓴 모델:** Go 함수와 대응하는 모델을 증명 보조기에 직접 쓰고 표본에서 대조하는 방식은 모델의 정리와 표본에서의 일치만 보장한다. 모든 입력에서 Go 함수가 모델과 같다는 것은 증명되지 않는다. 모델에서 뺀 동작(컨텍스트·할당·과금·취소 등)도 범위 밖이다.
- **비정상 종료:** 검증기가 crash하거나 간헐적으로 실패한 실행은 통과가 아니다. 같은 입력의 반복 실행 결과와 실행 조건을 기록한다.

위 확인 뒤에도 실제 Go 코드의 목표 속성을 스텁·사본 없이 증명할 경로가 없으면 미증명으로 보고하고 확인한 도구·경로의 한계를 함께 적는다. 구현 언어나 구조는 제품 요구로 정하며, 증명 작업에서 정하지 않는다.

Go에는 표현 변환 화이트리스트가 없다. 증명 편의를 위한 Go 제품 코드 변경은 모두 본문 3절의 금지에 해당한다. Rust 목록을 구조체 복사, unsafe 문자열 표현, 전역 초기화식 같은 Go 코드의 변경에 적용하지 않는다.

## 확인된 결함

아래는 표에 적은 버전에서 재현했거나 도구 문서가 밝힌 결함이다(2026-11 확인). 표준 라이브러리 명세처럼 빠르게 늘어나는 범위는 표에 두지 않고, 위 「표준 라이브러리」 항목대로 사용할 버전에서 확인한다. 다른 버전을 쓰면 각 항목을 같은 조건의 작은 입력으로 다시 실행해 확인하고, 실행으로 해결을 확인하기 전에는 남아 있는 것으로 본다. 대상 코드가 조건에 해당하면 그 조건에 의존하는 통과 결과는 증명으로 세지 않는다.

| 도구·버전 | 조건 | 관찰한 결과와 영향 | 근거 |
|---|---|---|---|
| Gobra `d2c5af54` | 인터페이스 값을 다른 인터페이스 타입으로 대입 | 원래 인터페이스의 명세가 대상 인터페이스의 명세를 정제하는지 검사하지 않아 0 errors로 통과한다. 구체 타입을 직접 대입하면 정상 거부한다. 이 통과 결과는 인터페이스 간 명세 정제의 증거가 아니다. | [#1112](https://github.com/viperproject/gobra/issues/1112) (확인 시 open) |
| Gobra `d2c5af54` | 다른 패키지에 구현된 인터페이스 메서드의 종료 측정 | 패키지 경계를 넘으면 종료 측정을 검사하지 않아 두 패키지 모두 0 errors다. 이 통과 결과는 그 호출의 종료 증거가 아니다. | [#1105](https://github.com/viperproject/gobra/issues/1105) (확인 시 open) |
| Gobra `d2c5af54` | closure spec을 통한 호출의 종료 측정 | `--overflow` 없이는 종료 측정을 검사하지 않아 0 errors다. `--overflow`를 켜면 overflow 변환 단계의 내부 오류(`LogicException`)로 실행이 끝났다. 이 통과 결과는 그 호출의 종료 증거가 아니고, 내부 오류로 끝난 실행은 overflow 검사의 결과가 아니다. | [#1106](https://github.com/viperproject/gobra/issues/1106) (확인 시 open) |
| Gobra `d2c5af54` | 같은 검증 입력의 반복 실행(macOS) | 스택 사용량이 실행마다 달랐고, 일부 실행은 프런트엔드 이름 해석 중 `StackOverflowError`로 종료됐다. 반복 실행별 종료 상태와 검증 결과를 기록하고, 한 번의 통과를 재현 가능한 결과로 세지 않는다. | 직접 재현 |
| Goose (Perennial `ddc0f0a`, `1486155`) | 패키지 변수 초기화식에서 배열 값을 반환하는 함수 호출(`var t = f()`, `f`의 결과가 `[4]uint64`인 사례) | Go 1.27.4에서 두 커밋 모두 `unsupported`로 번역을 거부했다. 같은 형태로 `[]uint64`를 반환하는 대조 사례는 두 커밋에서 번역됐다. `1486155`에서 `[4]uint64` 사례에 오류 무시 옵션을 쓰자 패키지 초기화 정의(`initialize'`)가 빠졌고, 그 변수를 읽는 함수의 정의는 생성됐다. | 직접 실행 |
| Perennial `1486155`의 Go 모델 | 문서가 unsound로 표기한 차이: map 키의 비교 가능성 검사, `range` 중 추가한 항목, nil을 통한 필드·원소 주소, nil 함수 호출, 패닉하는 defer 체인, 평가 순서, 할당 크기 한도, finalizer 미실행, 비공개 필드 이름, `unsafe` 포인터 범위, atomic 정렬·폭, 부동소수점 fused multiply-add | 실제 Go에서는 패닉하거나 다르게 동작하는 프로그램이 모델에서는 진행해 증명될 수 있다. 예를 들어 앞 필드가 NaN인 구조체 키는 뒤의 비교 불가능한 필드가 검사되지 않아, Go에서 패닉하는 map 삽입이 모델에서는 성공한다. 문서에는 플랫폼(gc, linux/amd64)·자원·환경의 신뢰 가정도 있다. 항목은 버전마다 바뀌므로 사용할 revision의 문서를 대상 코드가 쓰는 구문과 대조한다. | [알려진 한계](https://github.com/mit-pdos/perennial/blob/148615524d5a7b235c5c89e761091f32974bf7e1/docs/KNOWN_LIMITATIONS.md) |

## 실제 코드와 Go 의미

- `GOARCH`, `int`·`uint`·`uintptr`의 폭, build tag, 실제 선택 파일·메서드·의존성을 확인한다. build tag나 파일 선택으로 제품 실행 코드를 증명용 구현으로 바꿔 끼우지 않는다. ghost·annotation을 제외한 검증 대상 실행 코드와 실제 호출 대상이 제품 build와 같아야 한다.
- Go 정수 overflow는 언어에 정의된 동작이다. 수학 정수의 계산을 적용하려면 overflow가 없음을 보이거나 의도한 모듈러 의미를 명세한다. `MIN / -1`, 음수 나눗셈·나머지, shift, cast 등 실제 쓰는 연산을 확인한다.
- slice의 backing array 공유, map·pointer 상태, nil과 interface의 동적 값, 오류·panic·부수효과를 해당 계약에 반영한다. 인터페이스 호출은 실제 구현과 메서드 계약의 연결이 필요하다.
- `math/big`는 별도 제한이 없는 연산에서 인자 간 alias를 허용한다. receiver와 operand가 같은 실제 호출을 일괄 비앨리어싱 전제로 제외하지 않는다. 허용되는 alias와 공개 값·scratch의 소유권, 변경 권한을 구분해 계약과 caller를 연결한다.
- generics·reflection·unsafe·cgo·런타임 의존 동작은 해당 버전과 실제 경로로 확인한다. 미지원 경로를 정상 결과를 주는 스텁으로 바꿔 지원했다고 하지 않는다.

근거: [Go 언어 명세](https://go.dev/ref/spec), 특히 [정수 overflow](https://go.dev/ref/spec#Integer_overflow), [math/big의 receiver·alias 계약](https://pkg.go.dev/math/big#pkg-overview).

## Gobra

- 실제 `.go` 파일의 `//@`·`/*@ ... @*/` annotation을 처리하는 경로를 검토한다. `.gobra` 등에 제품과 다른 실행 구현을 만들지 않는다. 확장자나 생성 방식이 아니라 실제 입력과 실행 코드의 동일성으로 판단한다. 미지원 영역은 다른 방법으로 검증하거나 미증명으로 남긴다. annotation은 검증기가 소비하는 코드이므로 일반 설명 주석처럼 삭제하거나 수정하지 않는다.
- 사용할 버전의 유효 설정을 확인한다. 공식 옵션 정의에는 `--overflow`가 기본 비활성, `int`가 기본 64비트이며 `--int32`가 별도로 있다. 필요한 overflow 검사가 빠진 결과를 기계 정수 정합성 증명으로 보고하지 않는다. wrap이 계약이면 그 의미를 다룰 수 있는 방법을 선택한다.
- overflow 의무를 별도 증명으로 분리하면 같은 원본·전제·분기에 연결한다. guard뿐 아니라 성공·실패 경로의 실제 산술식과 중간 결과까지 덮어야 한다. 각 증명이 맡은 의무가 목표 입력·경로를 덮는지 확인하고, 한쪽의 미검증 영역을 다른 쪽의 성공으로 메우지 않는다.
- `trusted`나 본문 없는 함수는 계약을 가정한다. pre/postcondition을 생략하면 `true`가 될 수 있으므로, 통과한 함수에 실제로 필요한 명제가 있는지 확인한다. 자체 코드의 숨은 미증명 의무를 이런 선언으로 덮지 않는다.
- 기본 부분정확성과 `decreases`로 증명하는 종료를 구별한다. pure·ghost 함수의 종료와 일반 함수의 종료 요구도 확인한다.
- caller가 callee의 전제·permission을 넘기는지, callee의 사후조건·허용 변경 상태가 실제 구현과 일치하는지 확인한다. 가정한 외부 계약과 검증된 자체 계약을 분리한다.

근거: [전처리 구현](https://github.com/viperproject/gobra/blob/master/src/main/scala/viper/gobra/frontend/Gobrafier.scala), [옵션 정의](https://github.com/viperproject/gobra/blob/master/src/main/scala/viper/gobra/frontend/Config.scala), [계약·trusted·종료·permission](https://github.com/viperproject/gobra/blob/master/docs/tutorial.md).

## 동시성과 Goose / Perennial

- goroutine·channel·mutex가 전달하는 permission과 불변식을 확인한다. race-free는 알고리즘의 결과 정확성, deadlock freedom, starvation freedom, 결국 종료한다는 보장과 다르다. 요구된 속성에 필요한 스케줄링·공정성·환경 가정을 밝힌다.
- Go memory model의 happens-before와 동기화 계약에 연결한다. race-free 실행을 순차 일관 실행으로 해석할 수 있다는 성질만으로 전체 알고리즘의 정확성을 결론 내리지 않는다.
- Goose가 실제 제품 소스를 입력받는지 확인하고 생성 모델을 그 원본과 연결한다. 번역기가 받도록 별도 사본의 실행 코드를 고치거나 생성된 실행 의미를 수동·자동으로 치환하지 않는다. 선택한 Perennial 버전의 Go 의미·word-size·외부 라이브러리·파일시스템·네트워크 모델을 확인한다. crash 의미론이나 예제의 존재를 실제 저장소의 복구 보증으로 확대하지 않는다.
- 최종 정리까지 보조정리·callee 증명·환경 가정이 연결되는지 확인한다. Lean 경로의 전술·공리·산출물 감사는 [Lean 참조](lean.md)를 따른다. 다른 proof assistant를 사용하는 경로도 그 도구의 실제 의존성 보고로 확인한다.

근거: [Go memory model](https://go.dev/ref/mem), [Gobra 동시성 설명](https://github.com/viperproject/gobra/blob/master/docs/tutorial.md#concurrency), [Perennial의 의미와 신뢰 경계](https://github.com/mit-pdos/perennial).

## 산술 증명에서 방법을 바꿀 때

비선형 산술 때문에 solver가 반복해서 막히면 필요한 lemma를 분리하고 불필요한 전개를 줄인다. 다른 증명기로 lemma를 증명해 가져올 수 있다. 가져온 명제와 사용하는 계약의 대응 확인, 신뢰 기반의 보고는 [Lean 참조](lean.md)의 「다른 증명기의 결과와 합성」을 따른다. SMT를 함께 쓰면 Go 식, SMT 식, Gobra 계약 사이에서 비트 폭·signedness·cast·shift·overflow 의미를 대조하고, 어느 산출물을 어떤 검증기가 검사했는지 밝힌다. 작은 실제 함수 하나에서 이 연결부터 완결한다. 수동 대응을 기계가 검사한 연결로 표시하지 않는다.

Go extended GCD의 검증 연구는 Gobra와 Lean을 함께 사용하면서 일부 비트 연산 함수를 trusted로 남긴다. 이런 결과를 참고할 때는 증명된 알고리즘과 남은 자체 구현 의무를 구분한다. 검증 실행 시간과 작성·유지 비용도 따로 판단한다.

근거: [GCD: Garbled, Corrected, Demonstrandum](https://arxiv.org/html/2606.05796v1), 특히 명세·가정·검증 노력에 관한 절.
