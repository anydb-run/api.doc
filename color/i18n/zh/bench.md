基于 Apple M2 Max（ARM64 / ARMv8 NEON）与 AMD Ryzen AI Max+ 395（x86_64 / AVX2 + AVX-512），对比 `@color` 与 C `libwebp` 在标清与高清分辨率下 RGB8 / RGBA8 与 YUV420 互转及双线性色度上采样的吞吐：

![MoonBit color 与 C libwebp 吞吐对比](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- 正向转换（`rgb_to_yuv_512` 与 `rgba_to_yuv_1080p`）：采用多像素成组向量加载与整数定点数矩阵乘加，Native 后端在 NEON 与 AVX2 下合并色度下采样
- 逆向双线性上采样（`yuv_to_rgb_512` 与 `yuv_to_rgba_1080p`）：对比 `libwebp` 中的 `WebPPictureYUVAToARGB` 参考路径，保持 BT.601 输出比特一致性
- Wasm-GC 目标通过零分支 LUT 查表与扫描线展开替代逐像素乘法裁剪，兼顾跨平台确定性与执行速度
