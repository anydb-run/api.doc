Based on Apple M2 Max (ARM64 / ARMv8 Crypto) and AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES), comparing scalar sampling and bulk byte-fill throughput of `@rand.Rng`, the MoonBit standard library `@random.Rand` (ChaCha8), and Rust `fastrand` under Native and Wasm-GC release targets:

![MoonBit rand vs. standard library and Rust fastrand throughput comparison](https://x-0.kdns.fr/bxjTSzKA__iLzoMrId_RoIHCVRYDNVwez1OkBt9lgDA)

- `u64_1m`, `u32_range_1m`, and `f64_1m`: `@rand.Rng` delivers cryptographic-grade stream output via prefetch buffering combined with Lemire unbiased multiplication rejection sampling
- `fill_64k`: Invokes `@ihash.Stream::fill` directly on the underlying array, sustaining linear bandwidth on Native targets through AES-NI / ARMv8 Crypto and VAES hardware pipelines
- `shuffle_10k`: Evaluates contiguous-access overhead of Fisher-Yates in-place shuffling and range-indexed sampling
- Comparison baselines cover hardware instruction paths under Native and instruction-free emulation paths under Wasm-GC, to distinguish hardware throughput from pure register-computation differences
