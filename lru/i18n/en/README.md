# lru

A high-performance generic LRU cache library implemented purely in MoonBit, supporting both Native and Wasm-GC targets.

Employs a static index array combined with a doubly linked list of indices and a free-slot recycling linked list. After warmup, reads, writes, and evictions all complete in amortized constant time without frequent node object allocations. When entries are evicted, deleted, or the cache is resized, key-value references are automatically cleared so the GC can reclaim them promptly.

## Usage Example

Import in `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Create a fixed-capacity cache, promote entries on hit, and explicitly reserve eviction slots:

```moonbit
// Create a cache with a capacity limit and write key-value pairs
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// A read hit moves the entry to the most-recently-used end; peek preserves the original order
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Before writing a new item, you can preemptively evict the least recently used entry to consolidate external cleanup overhead
let pre_evict = cache.evict_if_full()
```

## Design and Performance

- The underlying implementation maintains the doubly linked list using integer indices instead of heap pointers, reducing GC scan pressure and improving cache locality
- The free-slot linked list, working together with a `Map[K, Int]` index, ensures that `get`, `put`, and `remove` all run in constant time
- Provides `evict_if_full()` and `pop_lru()`, allowing upper layers (such as PostgreSQL's prepared statement cache) to synchronously merge closed-statement messages into the same network round trip when evictions occur
- Supports dynamic runtime capacity adjustment (`resize`) and a zero-capacity disabled mode

## Interface Reference

### Construction and Capacity Queries

- `Lru(capacity)`：Constructs a cache with a maximum entry count; non-positive capacity automatically disables cache behavior
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: Queries or dynamically shrinks capacity; when the limit is exceeded, returns a list of evicted entries in LRU order

### Read, Write, and Eviction Operations

- `get(key)` / `peek(key)` / `contains(key)`: Look up an entry. Only `get` updates the most-recently-used order
- `peek_mru()` / `peek_lru()`: View the head or tail entry without changing the order
- `iter()`: Iterates over key-value pairs from most recently used to least recently used
- `put(key, val)` / `get_or_insert(key, init)`: Write an entry or lazily initialize it. When capacity is full, returns the evicted old key-value pair
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: Evict precisely, delete a single entry, or reset the internal storage

See [lru](https://atomgit.com/anydb/api/tree/main/lru) for source code and tests.
