# lb

純 MoonBit 實作的負載平衡與指數退避演算法函式庫，零外部依賴，同時支援 Native、Wasm-GC、Wasm 與 JS 目標。

抽離平滑加權輪詢、等機率與加權隨機洗牌，以及帶抖動的截斷指數退避演算法，不綁定系統時鐘或隨機來源，便於確定性單元測試與跨平台複用。

## 使用範例

在 `moon.pkg` 中匯入：

```moonbit
import {
  "anydb/api/lb",
}
```

設定指數退避與平滑加權輪詢排程器：

```moonbit
// 計算第 attempt 次重連的延遲，受上限限制並套用抖動策略
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// 依權重建立平滑加權輪詢排程器
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// 原地計算候選節點切片的容錯移轉順序
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## 演算法與特性

- `Swrr` 在所有節點權重相等時走常數時間游標輪詢快速路徑；非等權時維持平滑分佈，避免高權重節點連續突發
- `Swrr::order_subset`、`uniform_shuffle` 與 `weighted_shuffle` 均支援依索引區間原地重排，零額外切片配置
- `Backoff::delay_ms` 使用位元運算截斷上限與 `Int64` 算術防止位移溢位，支援 `None`、`Full` 與 `Equal` 抖動

## 介面說明

### 截斷指數退避

- `Jitter`：抖動模式列舉（`None`、`Full`、`Equal`）
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`：建構設定並計算退避毫秒數

### 平滑加權輪詢與洗牌

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`：建構與重設排程狀態
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`：選出下一個節點，或為候選切片排定優先順序
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`：不放回的等權與加權洗牌

### 錯誤類型

- `LbError`：包含 `InvalidBackoff` 與 `InvalidWeights`，提供 `message()` 方法

原始碼與測試請見 [lb](https://github.com/anydb-run/api/tree/main/lb)。
