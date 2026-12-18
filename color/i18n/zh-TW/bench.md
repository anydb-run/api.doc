基於 Apple M2 Max（ARM64 / ARMv8 NEON）與 AMD Ryzen AI Max+ 395（x86_64 / AVX2 + AVX-512），對比 `@color` 與 C `libwebp` 在標清與高清解析度下 RGB8 / RGBA8 與 YUV420 互轉及雙線性色度上採樣的吞吐量：

![MoonBit color 與 C libwebp 吞吐量對比](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- 正向轉換（`rgb_to_yuv_512` 與 `rgba_to_yuv_1080p`）：採用多像素成組向量載入與整數定點數矩陣乘加，Native 後端在 NEON 與 AVX2 下合併色度下採樣
- 逆向雙線性上採樣（`yuv_to_rgb_512` 與 `yuv_to_rgba_1080p`）：對比 `libwebp` 中的 `WebPPictureYUVAToARGB` 參考路徑，維持 BT.601 輸出位元一致性
- Wasm-GC 目標透過零分支 LUT 查表與掃描線展開取代逐像素乘法裁減，兼顧跨平台確定性與執行速度
