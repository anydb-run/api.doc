# icode/bench

MoonBit 序列化基准测试套件，在同一批数据集下对比 `icode`、`moonbitlang/protobuf` 与标准库 `@json` 的性能与体积。

## 测试数据集

- `log`：1 万条结构化访问日志
- `mesh`：2.5 万个 3D 三角形顶点网格
- `minecraft_savedata`：500 个深层嵌套玩家存档
- `mk48`：1 千条实时实体与地形更新帧

## 运行评测

分别在 Native 与 Wasm-GC 下运行 release 基准：

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

运行全部编解码往返校验与 `@bench` 冒烟测试：

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## 性能剖析与图表生成

采集 Native Time Profiler 热点样本（macOS `xctrace`）：

```bash
moon run --release --target native --profile icode/bench
```

导出 Wasm-GC 文本中间码（WAT）分析内联与边界检查：

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

本地预览或上传三库对比 SVG 图表并更新评测文档：

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
