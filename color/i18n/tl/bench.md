Batay sa Apple M2 Max (ARM64 / ARMv8 NEON) at AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512), ikumpara ang throughput ng `@color` at C `libwebp` sa paglipat ng RGB8 / RGBA8 at YUV420 sa standard at high-definition na resolution, kasama ang bilinear chroma upsampling:

![Paghahambing ng throughput ng MoonBit color at C libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Forward conversion (`rgb_to_yuv_512` at `rgba_to_yuv_1080p`): gumagamit ng multi-pixel grouped vector loading at integer fixed-point matrix multiply-add; pinagsasama ng Native backend ang chroma downsampling sa ilalim ng NEON at AVX2
- Reverse bilinear upsampling (`yuv_to_rgb_512` at `yuv_to_rgba_1080p`): ikumpara sa reference path na `WebPPictureYUVAToARGB` sa `libwebp`, habang pinapanatili ang bit consistency ng output sa BT.601
- Ang Wasm-GC target ay pumapalit sa per-pixel multiplication at clipping gamit ang zero-branch LUT lookup at scanline unrolling, na nagbabalanse ng cross-platform determinism at execution speed
