基于 Apple M2 Max（ARM64 / ARMv8 Crypto）与 AMD Ryzen AI Max+ 395（x86_64 / AVX-512 VAES），在 Native 与 Wasm-GC release 目标下对比 `@rand.Rng`、MoonBit 标准库 `@random.Rand`（ChaCha8）与 Rust `fastrand` 的标量采样及批量字节填充吞吐：

![MoonBit rand 与标准库及 Rust fastrand 吞吐对比](https://x-0.kdns.fr/bxjTSzKA__iLzoMrId_RoIHCVRYDNVwez1OkBt9lgDA)

- `u64_1m`、`u32_range_1m` 与 `f64_1m`：`@rand.Rng` 通过预读缓冲结合 Lemire 无偏乘法拒绝采样提供密码学级流输出
- `fill_64k`：直接向底层数组调用 `@ihash.Stream::fill`，在 Native 目标借助 AES-NI / ARMv8 Crypto 与 VAES 硬件流水线维持线性带宽
- `shuffle_10k`：评估 Fisher-Yates 原地洗牌与区间索引采样的连续访问开销
- 对比基线涵盖 Native 下硬件指令路径与 Wasm-GC 下无指令模拟路径，用以区分硬件吞吐与纯寄存器计算差异
