# blake3

BLAKE3 암호화 해시 및 청크별 Merkle 서브트리 검증 라이브러리로, 인터페이스와 동작이 Rust의 [b3_tree](https://github.com/u220/b3_tree) 사양과 호환됩니다.

일회성 해시, 스트림 증분 요약, XOF 임의 길이 확장 출력, 키 메시지 인증, 컨텍스트 키 파생, 청크별 서브해시 콜백 및 스트림 청크 병합(`Merger`)을 지원합니다. Native 타겟에서는 ARMv8 NEON 및 x86_64 AVX-512F+BW / AVX2 런타임 배포 C 확장을 활성화하고, Wasm 타겟에서는 SIMD128 병렬 압축을 활성화하며, Wasm-GC 및 JS 타겟에서는 할당 없는 스칼라 레지스터 구현으로 실행됩니다.

## 사용 예시

`moon.pkg`에 도입:

```moonbit
import {
  "anydb/api/blake3",
}
```

표준 요약, 키 해시 및 청크별 증분 병합 계산:

```moonbit
// 표준 일회성 해시 및 슬라이스 해시
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// 키 인증 및 컨텍스트 키 파생
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// 각 청크의 서브해시를 한 번에 출력하여 중단 지점 재개 및 청크 검증을 수행합니다.
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// 오프셋 위치의 단일 데이터 블록 서브해시를 독립적으로 계산한 뒤, 순서대로 병합하여 루트 해시를 복원합니다.
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

스트림 증분 해시, 청크별 서브해시 콜백 및 스트림 루트 병합:

```moonbit
// 표준 스트림 쓰기 및 확장 출력(XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// 스트림으로 데이터를 쓰며 청크 경계에서 서브해시 콜백을 트리거합니다.
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// 스트림 병합기를 사용해 서브해시를 순서대로 입력하여 루트 해시를 복원합니다.
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## 인터페이스 설명

### 기본 요약 및 키 모드

- `empty_hash()`: 빈 입력에 해당하는 표준 BLAKE3 요약값을 반환합니다.
- `hash(data)`: `BytesView`의 표준 요약값을 계산합니다.
- `hash_xof(data, out_len)`: 지정된 바이트 길이의 확장 가능 출력 요약 생성
- `keyed_hash(key, data)`: 키를 사용해 BLAKE3-MAC을 계산합니다.
- `derive_key(context, key_material)`: 도메인 분리 컨텍스트 문자열을 기반으로 키를 파생합니다.
- `hash_uint64_block(m0, ..., m15, block_len)`: 메시지 레지스터에 담긴 단일 블록에 대해 할당 없는 압축을 실행하고, 리틀 엔디안 순서의 앞 64비트 정수를 반환합니다.

### 청크 서브트리 및 병렬 병합

- `hash_with(data, on_block, block_size?)`: 2의 거듭제곱 청크 크기로 순회하며 각 청크의 `(offset, block_len, sub_hash)`를 출력하고 루트 해시를 반환합니다.
- `hash_blocks(data, block_size?)`: `(root_hash, block_hashes)` 튜플을 반환합니다.
- `part_hash(offset, is_only, data, block_size?)`: `offset` 정렬 위치의 단일 블록 데이터 서브해시를 독립적으로 계산합니다(총 길이가 단일 청크 크기를 초과하지 않을 경우 `is_only = true`로 설정).
- `merge_root(hashes)`: 순서대로 정렬된 각 청크의 서브해시를 한 번에 병합하여 루트 요약값을 복원합니다.
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`로 구성되며, 스트림 방식으로 서브해시를 증분 병합합니다.

### 스트림 증분 계산 및 상수

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: 다양한 유형의 스트림 해시기를 생성합니다.
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: `BytesView` 데이터를 증분 추가하거나 요약값을 추출하거나 상태를 재설정합니다.
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: 표준 길이 상수입니다.
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`을 포함하며, `message()` 메서드를 제공합니다.

## 성능 평가

${ ./bench.md }

평가 소스 코드 및 그래프 스크립트는 [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench)에서 확인할 수 있습니다.
