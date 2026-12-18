基于 Apple M2 Max（ARM64）与 AMD Ryzen AI Max+ 395（x86_64），在默认画布尺寸下对比 `@captcha`（Native C/SIMD 与 Wasm-GC）及 Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) 的生成、渲染与验证吞吐：

![MoonBit captcha 与 Rust captcha_verify 吞吐对比](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- 完整生成流程分别统计粒子渲染与动态 WebP 编码耗时，Native 后端启用结构体数组粒子相位、NEON / AVX2 天光绘制与无分支光斑混叠
- 提示坐标推导（`targets`）与点击核验（`verify`）仅涉及 BLAKE3 与 WyRand 状态计算，无需编码或解码像素缓冲
- Wasm-GC 与 Native 在相同配置、盐值与种子下产出逐坐标一致的命中位置
