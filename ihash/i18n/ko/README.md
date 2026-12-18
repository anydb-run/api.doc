# ihash

AES 라운드 함수와 다중 계층 SIMD 트리 폴딩 기반의 고속 해시, XOF 및 점프 가능한 키 스트림 라이브러리입니다. 동작은 Rust [ihash](https://github.com/u220/ihash) 프로토콜과 정합하며, 각 백엔드 타겟의 출력 비트가 동일합니다.

네이티브 타겟은 ARMv8 Crypto AES와 x86_64 AVX-512 VAES / AES-NI를 사용합니다(런타임 분배, 하드웨어 명령어를 지원하지 않는 프로세서는 스칼라로 폴백). Wasm 타겟은 SIMD128 VPERM AES를 활성화하며, Wasm-GC 및 JS 타겟은 힙 할당이 없는 T-Table AES를 실행합니다. 다양한 너비의 요약, `Hasher` 증분 해시, `seek` / `fork`를 지원하는 `Stream` 키 스트림 리더를 제공합니다.

## 사용 예시

`moon.pkg`에 도입:

```moonbit
import {
  "anydb/api/ihash",
}
```

다양한 비트 너비의 요약 계산, 증분 쓰기, 결정론적 키 스트림 파생:

```moonbit
// 64비트 및 256비트 요약을 한 번에 계산
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// 다양한 스칼라 및 바이트 슬라이스를 증분 스트림으로 쓰기
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// 임의 접근(seek) 및 분기(fork)가 가능한 키 스트림 생성
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## 인터페이스 설명

### 요약 계산

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: 복사 없는 `BytesView`를 수신하고 선택적으로 `seed`를 지정하여 다양한 너비의 리틀 엔디안 요약을 계산
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: `FixedArray[Byte]`를 위한 복사 없는 요약 인터페이스

### 증분 쓰기 및 스트림 키

- `Hasher`: `Hasher(seed?)` · `reset()` · `write_byte` · `write_uint16` · `write_uint32` · `write_uint64` · `write_uint128` · `update(view)` · `finalize` · `finalize_uint128`
- `Stream`: `Stream(data, seed?)` · `from_root(root)` · `root()` · `position()` · `seek(pos)` · `fork(label)` · `fill(dst, offset?, length?)` · `fill_uint64(dst, offset?, length?)` · `xor_in_place(buf, offset?, length?)` · `next_uint64()`

## 성능 평가

${ ./bench.md }

평가 소스 코드 및 차트 스크립트는 [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench)에서 확인합니다.
