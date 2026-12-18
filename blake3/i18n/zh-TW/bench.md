基於 Apple M2 Max（ARM64 / ARMv8 NEON）與 AMD Ryzen AI Max+ 395（x86_64 / AVX-512F+BW + AVX2），對比 `@blake3` 與官方 Rust `blake3` 及 [b3_tree](https://github.com/u220/b3_tree) 在連續輸入、分塊子樹（`hash_blocks`）與父節點歸併（`merge_root`）下的吞吐：

![MoonBit blake3 與 Rust blake3 及 b3_tree 吞吐對比](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- 短訊息（`hash_64b` 至 `hash_1k`）：單塊標量寄存器路徑直接壓縮，避免調度與 SIMD 裝填延遲
- 多塊與大訊息（`hash_16k` 至 `hash_4m`）：Native 目標在執行階段依處理器特性分發 ARMv8 NEON 或 x86 AVX2 / AVX-512 多塊並行壓縮內核
- `hash_blocks_4m` 與 `merge_root`：評估依固定大小劃分 Merkle 子樹與增量歸併根摘要的吞吐，輸出與 `b3_tree` 規範保持位元組一致
- Wasm-GC 目標執行標量寄存器路徑，兼顧跨平台移植性與輸出一致性
