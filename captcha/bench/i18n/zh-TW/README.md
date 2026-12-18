# captcha/bench

流光粒子點選驗證碼生成、粒子渲染、WebP 動畫編碼及點擊核驗端到端效能基準套件。

核心函式庫位於 [captcha](https://github.com/anydb-run/api/tree/main/captcha)，對比指標請參閱核心函式庫文件中的效能評測章節。

## 運行方式

運行 Native 與 Wasm-GC 端到端基準測試：

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

運行 MoonBit 與 Rust 端到端對比基準並產生結果：

```bash
bun ./captcha/bench/script/run.js
```

使用採樣與反組譯工具分析熱點函式：

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## 評測項目

- 挑戰完整生成：涵蓋佈局規劃、天光插值、粒子渲染及 WebP 動畫編碼的總耗時
- 僅粒子渲染：隔離統計 `targets` 佈局與每幀粒子及背景合成耗時
- 僅目標推導：評估純 BLAKE3 與 WyRand 座標衍生耗時
- 點擊校驗：評估儲存消費與圓域命中核驗耗時
