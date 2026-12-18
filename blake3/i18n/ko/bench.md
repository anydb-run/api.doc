Apple M2 Max(ARM64 / ARMv8 NEON) 및 AMD Ryzen AI Max+ 395(x86_64 / AVX-512F+BW + AVX2)를 기반으로 연속 입력, 청크 하위 트리(`hash_blocks`), 부모 노드 병합(`merge_root`) 상황에서 `@blake3`, 공식 Rust `blake3`, [b3_tree](https://github.com/u220/b3_tree)의 처리량을 비교합니다:

![MoonBit blake3, Rust blake3 및 b3_tree 처리량 비교](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- 짧은 메시지(`hash_64b` ~ `hash_1k`): 단일 블록 스칼라 레지스터 경로로 직접 압축하여 스케줄링 및 SIMD 로딩 지연을 방지
- 다중 블록 및 대용량 메시지(`hash_16k` ~ `hash_4m`): 네이티브 타겟은 실행 시 프로세서 특성에 따라 ARMv8 NEON 또는 x86 AVX2 / AVX-512 다중 블록 병렬 압축 커널을 분배
- `hash_blocks_4m` 및 `merge_root`: 고정 크기로 Merkle 하위 트리를 분할하고 루트 요약을 점진적으로 병합하는 경우의 처리량을 평가하며, 출력은 `b3_tree` 사양과 바이트 단위로 일치
- Wasm-GC 타겟은 스칼라 레지스터 경로를 실행하여 크로스 플랫폼 이식성과 출력 일관성을 모두 고려
