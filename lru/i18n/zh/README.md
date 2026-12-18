# lru

纯 MoonBit 实现的高性能泛型 LRU 缓存库，同时支持 Native 与 Wasm-GC 目标。

采用静态索引数组结合双向链表下标及空闲槽位回收链表设计，预热后读写与淘汰均在均摊常数时间内完成且无节点对象频繁分配；在条目淘汰、删除或缩容时自动清空键值引用以便 GC 及时回收。

## 使用示例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/lru",
}
```

创建定容缓存、查询命中提升以及显式预留淘汰槽位：

```moonbit
// 创建容量上限缓存并写入键值对
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// 读取命中会将其移至最近使用端，peek 则保持原顺序
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// 写入新项前可预先淘汰最久未用条目以合并外部清理开销
let pre_evict = cache.evict_if_full()
```

## 设计与性能

- 底层以整型下标代替堆指针维护双向链表，降低 GC 扫描压力并提升缓存局部性
- 空闲槽位链表与 `Map[K, Int]` 索引配合，使 `get`、`put` 与 `remove` 均为常数时间复杂度
- 提供 `evict_if_full()` 与 `pop_lru()`，允许上层（如 PostgreSQL 预编译语句缓存）在淘汰发生时同步将关闭语句报文合并至同一网络往返
- 支持运行时动态调整容量（`resize`）与零容量禁用模式

## 接口说明

### 构造与容量查询

- `Lru(capacity)`：按最大条目数构造缓存，非正容量自动关闭缓存行为
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`：查询或动态收缩容量，超出上限时按 LRU 顺序返回被淘汰条目列表

### 读写与淘汰操作

- `get(key)` / `peek(key)` / `contains(key)`：查找条目；仅 `get` 会更新最近使用顺序
- `peek_mru()` / `peek_lru()`：查看头尾条目而不改变顺序
- `iter()`：按最近使用到最久未用顺序遍历键值对
- `put(key, val)` / `get_or_insert(key, init)`：写入或延迟初始化，容量满时返回被淘汰的旧键值对
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`：精确淘汰、删除单个条目或重置内部存储

源码与测试见 [lru](https://atomgit.com/anydb/api/tree/main/lru)。
