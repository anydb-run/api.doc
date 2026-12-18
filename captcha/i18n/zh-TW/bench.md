以 Apple M2 Max（ARM64）與 AMD Ryzen AI Max+ 395（x86_64）為基礎，在預設畫布尺寸下比較 `@captcha`（Native C/SIMD 與 Wasm-GC）及 Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) 的生成、渲染與驗證吞吐量：

![MoonBit captcha 與 Rust captcha_verify 吞吐量比較](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- 完整生成流程分別統計粒子渲染與動態 WebP 編碼耗時，Native 後端啟用結構體陣列粒子相位、NEON / AVX2 天光繪製與無分支光斑混疊
- 提示座標推導（`targets`）與點擊驗證（`verify`）僅涉及 BLAKE3 與 WyRand 狀態計算，不需要編碼或解碼像素緩衝區
- Wasm-GC 與 Native 在相同設定、鹽值與種子下，產出逐座標一致的命中位置
