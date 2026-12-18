# webp/bench

WebP 编解码性能基准与 `libwebp` 双向一致性校验套件，在 ARM64（Apple M2 Max）与 x86_64（AMD Ryzen AI Max+ 395）上测量有损、无损、透明通道与动态图场景的 Native 与 Wasm-GC 性能。

核心库位于 [webp](https://atomgit.com/anydb/api/tree/main/webp)，对比指标见核心库文档中的性能评测章节。

## 运行方式

运行 Native 与 Wasm-GC 编码/解码吞吐基准：

```bash
./native.release.js webp/bench
./wasm.gc.release.js webp/bench
```

运行 `libwebp` 双向一致性校验与跨语言对照评测：

```bash
bun ./webp/bench/script/run.js
```

使用采样与反汇编工具分析热点耗时：

```bash
./tool/prof.js webp/bench
./tool/wat.js webp/bench
```

## 基准数据集

- `photo`（RGB8）：包含线性渐变与高频纹波，测试有损 VP8 与无损 VP8L
- `ui`（RGBA8）：包含纯色面板、透明阴影与渐变元素，测试 `VP8X + ALPH + VP8` 与色表无损压缩
- `anim_lossy`：动态光斑渐变序列，测试 `AnimEncoder` 差异裁剪与 `AnimDecoder` 按帧合成
- `anim_lossless`：局部运动方块序列，测试无损动画编码与还原
