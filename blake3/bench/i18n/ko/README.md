# blake3/bench

BLAKE3 암호화 해시 및 청크 서브트리 병합 성능 벤치마크 툴킷으로, 대상 간 처리량을 측정하고 공식 Rust `blake3` 및 `b3_tree`와 비교 평가합니다.

핵심 라이브러리는 [blake3](https://github.com/anydb-run/api/tree/main/blake3)에 있으며, 범용 벤치마크 도구는 [bench](https://github.com/anydb-run/api/tree/main/bench)에서 확인할 수 있습니다.

## 실행 방법

Native 또는 Wasm-GC 환경에서 release 벤치마크를 실행합니다(JSON 지표 출력):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Rust 대조군과 MoonBit 대상 간 종합 평가를 실행합니다:

```bash
bun ./blake3/bench/script/run.js
```

로컬에서 미리보거나 비교 SVG 차트를 생성하고, 핫스팟 샘플링 및 WAT 분석을 실행합니다:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## 평가 항목

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: 다양한 입력 크기에서 `@blake3.hash`의 단일 다이제스트 처리량
- `hash_blocks_4m`: `@blake3.hash_blocks`가 대용량 페이로드에서 모든 서브블록 해시를 출력하는 데 소요되는 시간
- `merge_root`: `@blake3.merge_root`가 서브블록 다이제스트 배열에 대해 Merkle 트리 병합을 실행하는 데 소요되는 시간
