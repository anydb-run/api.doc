Based on Apple M2 Max (ARM64 / ARMv8 Crypto) and AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI), comparing `@ihash` against Rust [ihash](https://github.com/u220/ihash) and the MoonBit standard library `@builtin.Hasher` on throughput for messages of varying sizes and CTR keystream fill:

![Throughput comparison: MoonBit ihash vs Rust ihash and standard library](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Short message range (`hash_16b` to `hash_256b`): focused on measuring fixed overhead from calling convention, stack frame setup, and single-round AES folding
- Medium-to-large message range (`hash_1k` to `hash_1m`): the Native target folds input blocks in parallel through a multi-lane hardware instruction pipeline, exploiting peak memory-access and decoding bandwidth
- `stream_1m`: evaluates the output throughput of `Stream::fill` generating the AES-CTR keystream in bulk via hardware instructions
- The Wasm-GC target runs a zero-heap-allocation T-table AES implementation, guaranteeing bit-for-bit parity with the Native and Rust reference implementations
