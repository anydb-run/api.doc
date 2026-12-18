# icode/lib

MoonBit의 열 기반 바이너리 직렬화 및 역직렬화 핵심 라이브러리로, Native(LLVM)와 Wasm-GC 두 타겟을 지원합니다.

동일한 종류의 필드를 열 단위로 재구성하여 압축함으로써 작은 크기와 높은 처리량을 모두 확보했으며, Rust 버전의 `icode`와 리틀 엔디언 라인 프로토콜을 일치시킵니다.

## 성능 평가

${ ./bench.md }

## 설치 및 사용 예시

의존성과 코드 생성 도구 설치：

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

`moon.pkg`에서 런타임 가져오기(`#icode.*`는 MoonBit 외부 도구 속성 네임스페이스에 속하며 컴파일러 경고를 전혀 발생시키지 않음)：

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

구조체 또는 열거형에 `#icode._` 마크를 추가하고 `icode-gen`을 실행하여 `*.icode.mbt` 인코딩/디코딩 코드를 생성한 후 직접 호출：

```moonbit
// 직접 인코딩 및 디코딩
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// 출력 버퍼를 재사용하여 메모리 할당 감소
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// 사용자 정의 디코딩 길이 제한(악의적인 비정상 입력 방지)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## 핵심 인터페이스

- `encode`: `Encode`를 구현한 값을 결정론적 리틀 엔디언 바이트 스트림으로 직렬화합니다.
- `encode_with_out`: `Out` 버퍼를 재사용하여 직렬화합니다.
- `decode`: 기본 제한을 사용하여 `Decode`를 구현한 값을 디코딩하며, 실패 시 `IcodeError`를 발생시킵니다.
- `decode_with_limit`: 사용자 정의 열 길이 제한을 사용하여 디코딩합니다.
- `Out::new` / `Out::clear`: 재사용 가능한 인코딩 버퍼를 생성하고 초기화합니다.
- `IcodeError`: 디코딩 오류 열거형(경계 초과, 잘못된 인코딩, UTF-8 검증 실패, 중복 키 등 포함)
