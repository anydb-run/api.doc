On Apple M2 Max (ARM64) and AMD Ryzen AI Max+ 395 (x86_64), at the default canvas size, comparing `@captcha` (Native C/SIMD and Wasm-GC) against Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) for generation, rendering, and verification throughput:

![MoonBit captcha vs. Rust captcha_verify throughput comparison](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- The full generation pipeline separately tracks particle rendering and dynamic WebP encoding latency; the Native backend enables SoA particle phase, NEON / AVX2 skylight rendering, and branchless light-spot blending
- Hint coordinate derivation (`targets`) and click verification (`verify`) only involve BLAKE3 and WyRand state computation; no pixel buffer encoding or decoding is required
- Wasm-GC and Native produce coordinate-identical hit positions under the same configuration, salt value, and seed
