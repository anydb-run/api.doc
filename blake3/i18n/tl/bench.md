Batay sa Apple M2 Max (ARM64 / ARMv8 NEON) at AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2), ihambing ang throughput ng `@blake3` laban sa opisyal na Rust `blake3` at [b3_tree](https://github.com/u220/b3_tree) sa tuloy-tuloy na input, mga chunked subtree (`hash_blocks`), at parent-node merging (`merge_root`):

![Paghahambing ng throughput ng MoonBit blake3, Rust blake3, at b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Maiikling mensahe (`hash_64b` hanggang `hash_1k`): direktang compression sa single-block na scalar register path, upang maiwasan ang scheduling at SIMD load latency
- Maraming block at malalaking mensahe (`hash_16k` hanggang `hash_4m`): ipapamahagi ng Native target sa runtime, batay sa features ng processor, ang ARMv8 NEON o x86 AVX2 / AVX-512 multi-block parallel compression kernel
- `hash_blocks_4m` at `merge_root`: suriin ang throughput ng paghahati ng Merkle subtree sa fixed-size na bahagi at incremental na pag-merge ng root digest; mananatiling byte-consistent ang output sa specification ng `b3_tree`
- Para sa Wasm-GC target, ginagamit ang scalar register path upang mapanatili ang cross-platform portability at output consistency
