基于 Apple M2 Max（ARM64 / ARMv8 Crypto）与 AMD Ryzen AI Max+ 395（x86_64 / AVX-512 VAES + AES-NI），对比 `@ihash` 与 Rust [ihash](https://github.com/u220/ihash) 及 MoonBit 标准库 `@builtin.Hasher` 在多尺寸消息与 CTR 密钥流填充下的吞吐：

![MoonBit ihash 与 Rust ihash 及标准库吞吐对比](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- 短消息区间（`hash_16b` 至 `hash_256b`）：重点衡量调用约定、栈帧准备与单轮 AES 折叠的固定开销
- 中大消息区间（`hash_1k` 至 `hash_1m`）：Native 目标通过多通道硬件指令流水线并行折叠输入块，发挥访存与解码带宽上限
- `stream_1m`：评估 `Stream::fill` 通过硬件指令批量生成 AES-CTR 密钥流的输出吞吐
- Wasm-GC 目标运行零堆分配 T-Table AES 实现，保证与 Native 与 Rust 参考实现比特一致
