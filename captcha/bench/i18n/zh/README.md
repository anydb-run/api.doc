# captcha/bench

流光粒子点选验证码生成、粒子渲染、WebP 动画编码及点击核验端到端性能基准套件。

核心库位于 [captcha](https://github.com/anydb-run/api/tree/main/captcha)，对比指标见核心库文档中的性能评测章节。

## 运行方式

运行 Native 与 Wasm-GC 端到端基准测试：

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

运行 MoonBit 与 Rust 端到端对比基准并生成结果：

```bash
bun ./captcha/bench/script/run.js
```

使用采样与反汇编工具分析热点函数：

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## 评测项目

- 挑战完整生成：涵盖布局规划、天光插值、粒子渲染及 WebP 动画编码的总耗时
- 仅粒子渲染：隔离统计 `targets` 布局与每帧粒子及背景合成耗时
- 仅目标推导：评估纯 BLAKE3 与 WyRand 坐标派生耗时
- 点击校验：评估存储消费与圆域命中核验耗时
