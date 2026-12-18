# heap

完全以 MoonBit 實作的通用二叉最小堆與可索引最小堆函式庫，零外部依賴，同時支援 Native、Wasm-GC、Wasm 與 JS 目標。

`MinHeap` 提供輕量優先佇列與線性時間的 Floyd 建堆；`IndexedHeap` 透過具備代際與紀元驗證的 `Handle`，支援對任意元素進行對數時間的刪除與優先級更新，適用於異步計時器排程與連線閒置驅逐。

## 使用範例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/heap",
}
```

使用一般最小堆與可動態刪除與修改的索引最小堆：

```moonbit
// 以線性時間原地建堆並彈出最小元素
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// 使用 IndexedHeap 管理隨時可取消或調整優先級的工作句柄
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## 設計與特性

- 下濾與上濾採用空穴移動，減少每次交換時陣列的寫回次數
- `IndexedHeap` 透過閒置槽位堆疊複用內部儲存空間，移除元素時會立即清空引用，以便 GC 回收
- `Handle` 會攜帶槽位代際與清零紀元，避免已刪除或已清空的句柄誤操作新寫入的項目

## 介面說明

### 通用最小堆

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`：根據 `Compare` 或自訂比較器建立空堆
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`：以線性時間建堆
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`：入堆、出堆與單次下濾替換堆頂的操作

### 可索引最小堆

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`：建立索引最小堆
- `push(val)`：插入元素並傳回可用於定位的不透明 `Handle`
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`：查詢或彈出最小項目
- `remove(handle)` / `update(handle, val)`：根據句柄在對數時間內刪除或更新節點並重新排列堆序；若句柄失效則傳回 `None`
- `length()` / `is_empty()` / `clear()`：查詢數量與清空重設（使舊句柄失效）

原始碼與測試請見 [heap](https://github.com/anydb-run/api/tree/main/heap)。
