Based on Apple M2 Max (ARM64 / ARMv8 NEON) and AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512), comparing `@color` vs. C `libwebp` throughput for RGB8 / RGBA8 ↔ YUV420 conversion and bilinear chroma upsampling at SD and HD resolutions:

![MoonBit color vs. C libwebp throughput comparison](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Forward conversion (`rgb_to_yuv_512` and `rgba_to_yuv_1080p`): uses multi-pixel grouped vector loads with integer fixed-point matrix multiply-accumulate; the Native backend fuses chroma subsampling under NEON and AVX2.
- Inverse bilinear upsampling (`yuv_to_rgb_512` and `yuv_to_rgba_1080p`): benchmarked against the `WebPPictureYUVAToARGB` reference path in `libwebp`, maintaining bit-exact BT.601 output.
- The Wasm-GC target replaces per-pixel multiply-and-clamp with zero-branch LUT lookups and scanline unrolling, balancing cross-platform determinism and execution speed.
