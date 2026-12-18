# icode/bench

MoonBit 序列化基準測試套件，在同一批資料集下比較 `icode`、`moonbitlang/protobuf` 與標準函式庫 `@json` 的效能與體積。

## 測試資料集

- `log`：1 萬筆結構化存取日誌
- `mesh`：2.5 萬個 3D 三角形頂點網格
- `minecraft_savedata`：500 個深層巢狀玩家存檔
- `mk48`：1 千筆即時實體與地形更新影格

## 執行評測

分別在 Native 與 Wasm-GC 下執行 release 基準測試：

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

執行所有編解碼往返驗證與 `@bench` 冒煙測試：

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## 效能剖析與圖表產生

收集 Native Time Profiler 熱點樣本（macOS `xctrace`）：

```bash
moon run --release --target native --profile icode/bench
```

匯出 Wasm-GC 文字中間碼（WAT）以分析內聯與邊界檢查：

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

本機預覽或上傳三庫比較 SVG 圖表，並更新評測文件：

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
