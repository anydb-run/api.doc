# lru

純 MoonBit 實作的高效能泛型 LRU 快取庫，同時支援 Native 與 Wasm-GC 目標。

採用靜態索引陣列結合雙向鏈結表下標及閒置槽位回收鏈結表設計，預熱後讀寫與淘汰均在均攤常數時間內完成，且無節點物件頻繁分配；在條目淘汰、刪除或縮容時自動清空鍵值引用，以便 GC 及時回收。

## 使用範例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/lru",
}
```

建立固定容量快取、查詢命中提升以及顯式預留淘汰槽位：

```moonbit
// 建立容量上限快取並寫入鍵值對
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// 讀取命中會將其移至最近使用端，peek 則保持原順序
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// 寫入新項前可預先淘汰最久未用條目，以合併外部清理開銷
let pre_evict = cache.evict_if_full()
```

## 設計與效能

- 底層以整數下標取代堆指標維護雙向鏈結表，降低 GC 掃描壓力並提升快取局部性
- 閒置槽位鏈結表與 `Map[K, Int]` 索引配合，使 `get`、`put` 與 `remove` 均為常數時間複雜度
- 提供 `evict_if_full()` 與 `pop_lru()`，允許上層（如 PostgreSQL 預編譯語句快取）在淘汰發生時同步將關閉語句訊息合併至同一個網路往返
- 支援執行時動態調整容量（`resize`）與零容量停用模式

## 介面說明

### 建構與容量查詢

- `Lru(capacity)`：按最大條目數建構快取，非正容量自動關閉快取行為
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`：查詢或動態縮小容量，超出上限時按 LRU 順序傳回被淘汰條目清單

### 讀寫與淘汰操作

- `get(key)` / `peek(key)` / `contains(key)`：搜尋條目；僅 `get` 會更新最近使用順序
- `peek_mru()` / `peek_lru()`：查看頭尾條目而不改變順序
- `iter()`：按最近使用到最久未用順序遍歷鍵值對
- `put(key, val)` / `get_or_insert(key, init)`：寫入或延遲初始化，容量滿時傳回被淘汰的舊鍵值對
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`：精確淘汰、刪除單一條目或重設內部儲存

原始碼與測試見 [lru](https://atomgit.com/anydb/api/tree/main/lru)。
