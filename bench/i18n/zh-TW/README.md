# bench

跨子包共享的性能微基準輔助庫，提供自適應中位數計時器、確定性測試資料建構器與 JSON 指標格式化工具，支援 Native、Wasm、Wasm-GC 與 JS 目標。

## 使用範例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

使用自適應中位數計時器測量同步與非同步核心耗時，並輸出統一結構化指標：

```moonbit
// 準備確定性輸入切片並執行自適應微基準計時
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// 按位元組吞吐量格式輸出 JSON 指標
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## 介面說明

### 自適應中位數計時

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`：透過單次預熱或時間預算校準迭代次數並回傳 `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`：測量非同步工作負載的每輪中位數微秒耗時

### 確定性資料與 JSON 指標

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`：產生跨基準測試可重現的偽隨機位元組序列
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`：建構標準基準結果 JSON 物件

原始碼與測試見 [bench](https://atomgit.com/anydb/api/tree/main/bench)。
