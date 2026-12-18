基于 `photo`、`ui`、`anim_lossy` 与 `anim_lossless` 工作负载，分别在 Apple M2 Max（ARM64 / ARMv8 NEON）与 AMD Ryzen AI Max+ 395（x86_64 / AVX2 + SSE4.1）上测试 Native 与 Wasm-GC 的编码、解码吞吐与压缩表现，并对比纯 MoonBit 生态库 [moonbitstack/moonimage](https://mooncakes.io/docs/#/moonbitstack/moonimage/)、[mizchi/image](https://mooncakes.io/docs/#/mizchi/image/)、[WENwenZU/moon-webp](https://mooncakes.io/docs/#/WENwenZU/moon-webp/) 与 C `libwebp`：

![MoonBit webp 与竞品库及 libwebp 编解码吞吐对比](https://x-0.kdns.fr/TB1N55MbtRKodus-1k8D_B-1OYK5-7pF_xIdHUNTXfs)

![MoonBit webp 与竞品库输出体积及 PSNR 对比](https://x-0.kdns.fr/hyEzNLbJZEg-upbiHN8o44vEWX4-UfRfQRhL5Jkmx44)

- 测试负载涵盖照片有损（VP8）、照片无损（VP8L）、界面透明有损（VP8X + ALPH + VP8）、界面透明无损以及有损与无损动态图序列
- Native 目标下通过 C/SIMD 融合宏块编解码、环路滤波、VP8L 预测与动画差异包围盒计算；Wasm-GC 目标运行纯标量与 SWAR 路径
- 格式互通校验确保 `@webp` 与 C `libwebp` 之间的静态图、透明通道及多帧动画双向解码保持通过；竞品库存在部分无损解码报错、`moon-webp` 仅支持解码，以及部分动画路径仅支持无损输出等特性差异
