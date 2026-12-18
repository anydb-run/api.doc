# heap

纯 MoonBit 实现的通用二叉最小堆与可索引最小堆库，零外部依赖，同时支持 Native、Wasm-GC、Wasm 与 JS 目标。

`MinHeap` 提供轻量优先队列与线性时间 Floyd 建堆，`IndexedHeap` 通过带代际与纪元校验的 `Handle` 支持对任意元素的对数时间删除与优先级更新，适合异步定时器调度与连接空闲驱逐。

## 使用示例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/heap",
}
```

使用普通最小堆与可动态删改的索引最小堆：

```moonbit
// 线性时间原地建堆并弹出最小元素
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// 使用 IndexedHeap 管理可随时取消或调整优先级的任务句柄
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## 设计与特性

- 下滤与上滤采用空穴移动，减少每次交换的数组写回次数
- `IndexedHeap` 通过空闲槽位栈复用内部存储，在移除元素时立即清空引用以便 GC 回收
- `Handle` 携带槽位代际与清零纪元，避免已删除或已清空句柄误操作新写入条目

## 接口说明

### 通用最小堆

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`：按 `Compare` 或自定义比较器创建空堆
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`：线性时间建堆
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`：入堆、出堆与单次下滤替换堆顶操作

### 可索引最小堆

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`：创建索引最小堆
- `push(val)`：插入元素并返回可用于定位的不透明 `Handle`
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`：查询或弹出最小条目
- `remove(handle)` / `update(handle, val)`：按句柄在对数时间内删除或更新节点并重排堆序，句柄失效时返回 `None`
- `length()` / `is_empty()` / `clear()`：查询数量与清空重置（使旧句柄失效）

源码与测试见 [heap](https://github.com/anydb-run/api/tree/main/heap)。
