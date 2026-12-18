Comparing `@blake3` against the official Rust `blake3` and [b3_tree](https://github.com/u220/b3_tree) on Apple M2 Max (ARM64 / ARMv8 NEON) and AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2), measuring throughput under continuous input, chunked subtrees (`hash_blocks`), and parent-node merging (`merge_root`):

![MoonBit blake3 vs. Rust blake3 and b3_tree throughput comparison](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Short messages (`hash_64b` to `hash_1k`): The single-block scalar register path compresses directly, avoiding scheduling and SIMD load latency
- Multi-block and large messages (`hash_16k` to `hash_4m`): The native target dispatches ARMv8 NEON or x86 AVX2 / AVX-512 multi-block parallel compression kernels at runtime based on processor capabilities
- `hash_blocks_4m` and `merge_root`: Evaluate throughput for dividing Merkle subtrees into fixed-size chunks and incrementally merging root digests; output remains byte-consistent with the `b3_tree` specification
- The Wasm-GC target runs the scalar register path, balancing cross-platform portability with output consistency
