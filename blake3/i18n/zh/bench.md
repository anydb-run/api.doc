基于 Apple M2 Max（ARM64 / ARMv8 NEON）与 AMD Ryzen AI Max+ 395（x86_64 / AVX-512F+BW + AVX2），对比 `@blake3` 与官方 Rust `blake3` 及 [b3_tree](https://github.com/u220/b3_tree) 在连续输入、分块子树（`hash_blocks`）与父节点归并（`merge_root`）下的吞吐：

![MoonBit blake3 与 Rust blake3 及 b3_tree 吞吐对比](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- 短消息（`hash_64b` 至 `hash_1k`）：单块标量寄存器路径直接压缩，避免调度与 SIMD 装填延迟
- 多块与大消息（`hash_16k` 至 `hash_4m`）：Native 目标在运行时按处理器特性分发 ARMv8 NEON 或 x86 AVX2 / AVX-512 多块并行压缩内核
- `hash_blocks_4m` 与 `merge_root`：评估按固定大小划分 Merkle 子树与增量归并根摘要的吞吐，输出与 `b3_tree` 规范保持字节一致
- Wasm-GC 目标运行标量寄存器路径，兼顾跨平台移植性与输出一致性
