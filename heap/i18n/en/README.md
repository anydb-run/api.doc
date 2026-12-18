# heap

A general-purpose binary min-heap and indexable min-heap library implemented entirely in MoonBit, with zero external dependencies, supporting Native, Wasm-GC, Wasm, and JS targets.

`MinHeap` provides a lightweight priority queue and linear-time Floyd heap construction. `IndexedHeap` supports logarithmic-time deletion and priority updates for any element via `Handle`s with generation and epoch validation, making it suitable for asynchronous timer scheduling and idle-connection eviction.

## Usage Examples

Import in `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

Using a regular min-heap and an indexable min-heap that supports dynamic deletion and modification:

```moonbit
// Build the heap in linear time in place and pop the minimum element
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Use IndexedHeap to manage task handles whose priorities can be canceled or adjusted at any time
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Design and Features

- Sift-down and sift-up use hole shifting to reduce the number of array write-backs per swap
- `IndexedHeap` reuses internal storage via a stack of free slots, clearing references immediately upon element removal to enable GC reclamation
- `Handle` carries a slot generation and a clear epoch to prevent deleted or cleared handles from mistakenly operating on newly written entries

## API Reference

### Generic min-heap

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: create an empty heap using a `Compare` or a custom comparator
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: Build a heap in linear time
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: heap insertion, removal, and single sift-down to replace the top element

### Indexable min-heap

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: create an indexable min-heap
- `push(val)`: Insert an element and return an opaque `Handle` that can be used to locate it
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: Query or pop the minimum entry
- `remove(handle)` / `update(handle, val)`: delete or update a node by handle in logarithmic time and re-establish heap order; return `None` if the handle is stale
- `length()` / `is_empty()` / `clear()`: query the element count and clear/reset the heap (invalidating old handles)

See [heap](https://github.com/anydb-run/api/tree/main/heap) for source code and tests.
