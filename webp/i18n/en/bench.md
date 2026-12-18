Based on the `photo`, `ui`, `anim_lossy`, and `anim_lossless` workloads, encode and decode throughput and compression performance were benchmarked on both Apple M2 Max (ARM64 / ARMv8 NEON) and AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + SSE4.1) for the Native and Wasm-GC targets, and compared against the pure MoonBit ecosystem libraries [moonbitstack/moonimage](https://mooncakes.io/docs/#/moonbitstack/moonimage/), [mizchi/image](https://mooncakes.io/docs/#/mizchi/image/), [WENwenZU/moon-webp](https://mooncakes.io/docs/#/WENwenZU/moon-webp/), and C `libwebp`:

![MoonBit webp vs. competing libraries and libwebp: encode/decode throughput comparison](https://x-0.kdns.fr/TB1N55MbtRKodus-1k8D_B-1OYK5-7pF_xIdHUNTXfs)

![MoonBit webp vs. competing libraries: output size and PSNR comparison](https://x-0.kdns.fr/hyEzNLbJZEg-upbiHN8o44vEWX4-UfRfQRhL5Jkmx44)

- Test workloads cover photo lossy (VP8), photo lossless (VP8L), UI transparent lossy (VP8X + ALPH + VP8), UI transparent lossless, and lossy and lossless animated image sequences
- The Native target uses C/SIMD-fused macroblock encode/decode, loop filtering, VP8L prediction, and animation diff bounding-box computation; the Wasm-GC target runs pure scalar and SWAR paths
- Format interoperability checks ensure that bidirectional decoding between `@webp` and C `libwebp` for static images, alpha channels, and multi-frame animations continues to pass; competing libraries exhibit behavioral differences such as partial lossless decode errors, `moon-webp` supporting decode only, and certain animation paths supporting lossless output only
