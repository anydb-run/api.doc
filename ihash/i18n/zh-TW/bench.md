基於 Apple M2 Max（ARM64 / ARMv8 Crypto）與 AMD Ryzen AI Max+ 395（x86_64 / AVX-512 VAES + AES-NI），對比 `@ihash` 與 Rust [ihash](https://github.com/u220/ihash) 及 MoonBit 標準庫 `@builtin.Hasher` 在多尺寸訊息與 CTR 金鑰流填充下的吞吐：

![MoonBit ihash 與 Rust ihash 及標準庫吞吐對比](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- 短訊息區間（`hash_16b` 至 `hash_256b`）：重點衡量呼叫約定、堆疊幀準備與單輪 AES 折疊的固定開銷
- 中大訊息區間（`hash_1k` 至 `hash_1m`）：Native 目標透過多通道硬體指令流水線並行折疊輸入區塊，發揮記憶體存取與解碼頻寬上限
- `stream_1m`：評估 `Stream::fill` 透過硬體指令批次產生 AES-CTR 金鑰流的輸出吞吐
- Wasm-GC 目標運行零堆配置 T-Table AES 實作，確保與 Native 及 Rust 參考實作比特一致
