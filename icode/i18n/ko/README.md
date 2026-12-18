# anydb/icode

Native(LLVM)와 Wasm-GC 이중 타겟을 대상으로 하는 MoonBit 컬럼형 바이너리 직렬화·역직렬화 라이브러리로, Rust 버전 `icode` 및 JS 버전 `@i18n.site/icode`와 리틀 엔디안 와이어 프로토콜의 바이트 단위 호환성을 유지합니다.

동일 유형 필드를 컬럼별로 재구성하고, 비트 압축·PFOR 이상치 패치·문자열 분할 사전·v128 SIMD/스칼라 채널을 결합하여 고처리량과 낮은 인코딩 크기를 동시에 충족합니다.

## 설치 및 구성

프로젝트에 런타임 의존성을 추가하고 코드 생성 CLI 도구를 설치합니다:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

인코딩 및 디코딩이 필요한 패키지 디렉터리에 `moon.pkg`를 구성합니다(MoonBit 외부 도구 속성 네임스페이스 `#icode.*`를 적용하며, 컴파일러 경고 0건으로 어떠한 경고도 비활성화할 필요가 없습니다)：

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## 시작하기

구조체 또는 열거형에 `#icode._`를 부착합니다(또는 `#icode.encode` / `#icode.decode`를 개별 부착)：

```moonbit
#icode._
pub enum Kind {
  Sensor
  Gateway
}

#icode._
pub struct Metric {
  id : UInt
  kind : Kind
  label : String
  value : Float
}
```

`icode-gen`을 실행하여 같은 디렉터리의 `*.icode.mbt` 인코딩/디코딩 코드를 생성합니다(CI 검증 모드에서는 `icode-gen --check` 사용):

```bash
icode-gen
icode-gen --check
```

비즈니스 코드에서 직접 직렬화 또는 역직렬화합니다:

```moonbit
// 직접 인코딩 및 디코딩
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// 출력 버퍼 재사용으로 메모리 할당 감소
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// 사용자 정의 디코딩 길이 상한 (악성 변형 입력 방지)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## 모듈 구성

- `anydb/icode/lib`: 핵심 컬럼형 바이너리 런타임(`Encode`, `Decode`, `Out`, `IcodeError`, SIMD 및 스칼라 압축 디코더)
- `anydb/icode/ast`：`moonbitlang/parser` 기반 `#icode.*` 구문 파싱 및 코드 생성기 라이브러리
- `anydb/icode/icode-gen`: 독립 실행형 코드 생성 도구 `icode-gen`, 소스 코드를 스캔하여 `*.icode.mbt`를 생성

## 성능 벤치마크

`log`, `mesh`, `minecraft_savedata`, `mk48` 4개 벤치마크를 기반으로, Native(Apple M2 Max)와 Wasm-GC(moonrun release) 환경에서 공식 `moonbitlang/protobuf`와 `@json`을 비교합니다:

- `moonbitlang/protobuf` 대비：듀얼 타겟 직렬화 기하 평균 처리량 16.5배 향상(Native 31.0배, Wasm-GC 8.8배), 역직렬화 10.8배 향상(Native 8.9배, Wasm-GC 13.0배), 원본 크기 57.5% 감소
- `core/json` 대비：듀얼 타겟 직렬화 기하 평균 처리량 23.6배 향상(Native 33.1배, Wasm-GC 16.8배), 역직렬화 28.8배 향상(Native 26.7배, Wasm-GC 31.1배), 원본 크기 87.6% 감소

![MoonBit 직렬화 및 역직렬화 처리량 비교(Native 및 Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit 인코딩 용량 비교 (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
