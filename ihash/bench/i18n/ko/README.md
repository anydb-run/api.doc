# ihash/bench

비암호학 고속 해시 및 키 스트림 생성 벤치마크 툴킷으로, [ihash](https://github.com/anydb-run/api/tree/main/ihash)를 MoonBit 표준 라이브러리 `Hasher` 및 Rust 참조 구현과 처리량을 비교합니다.

## 실행 방법

Native 또는 Wasm-GC 환경에서 release 벤치마크를 실행합니다:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Rust 대조군과 MoonBit 교차 타겟 종합 평가를 실행합니다:

```bash
bun ./ihash/bench/script/run.js
```

비교 SVG 차트를 미리 보거나 생성하고 성능 프로파일링을 실행합니다:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## 평가 항목

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: 다양한 입력 바이트 길이에서 `@ihash.hash64`와 표준 라이브러리 `Hasher`의 다이제스트 처리량 비교
- `stream_1m`: `@ihash.Stream::fill`이 1 MiB 의사 난수 키 스트림을 연속 생성하는 처리량
