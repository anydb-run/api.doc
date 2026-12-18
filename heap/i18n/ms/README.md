# heap

Pustaka timbunan minimum binari umum dan timbunan minimum boleh indeks yang dilaksanakan sepenuhnya dalam MoonBit, tanpa kebergantungan luaran, serta menyokong sasaran Native, Wasm-GC, Wasm dan JS.

`MinHeap` menyediakan baris giliran ringan dan pembinaan timbunan Floyd dalam masa linear, manakala `IndexedHeap` menyokong pemadaman dan pengemaskinian keutamaan bagi sebarang unsur dalam masa logaritma melalui `Handle` yang dilengkapi pengesahan generasi dan era, sesuai untuk penjadualan pemasa asinkronus dan penyingkiran sambungan terbiar.

## Contoh penggunaan

Masukkan dalam `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

Gunakan timbunan minimum biasa dan timbunan minimum boleh indeks yang boleh dipadam dan diubah secara dinamik:

```moonbit
// Bina timbunan di tempat dalam masa linear dan keluarkan unsur terkecil
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Gunakan IndexedHeap untuk mengurus pemegang tugas yang boleh dibatalkan atau diubah keutamaannya pada bila-bila masa
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Reka bentuk dan ciri

- Penapisan ke bawah dan ke atas menggunakan anjakan lubang untuk mengurangkan bilangan penulisan semula tatasusunan bagi setiap pertukaran
- `IndexedHeap` menggunakan semula storan dalaman melalui tindanan slot terbiar, dan mengosongkan rujukan serta-merta semasa pemadaman unsur agar dapat dikutip semula oleh GC
- `Handle` membawa generasi slot dan era penyahsifaran untuk mengelakkan operasi tersilap pada entri baharu oleh pemegang yang telah dipadam atau dikosongkan

## Penerangan antara muka

### Timbunan minimum umum

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: mencipta timbunan kosong berdasarkan `Compare` atau pembanding tersuai
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: membina timbunan dalam masa linear
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: operasi memasukkan, mengeluarkan dan menggantikan puncak timbunan melalui satu penapisan ke bawah

### Timbunan minimum boleh indeks

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: mencipta timbunan minimum boleh indeks
- `push(val)`: memasukkan unsur dan mengembalikan `Handle` legap yang boleh digunakan untuk melaraskan lokasinya
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: menyemak atau mengeluarkan entri terkecil
- `remove(handle)` / `update(handle, val)`: memadam atau mengemas kini nod berdasarkan pemegang dalam masa logaritma dan menyusun semula susunan timbunan; mengembalikan `None` jika pemegang telah luput
- `length()` / `is_empty()` / `clear()`: menyemak bilangan unsur serta mengosongkan dan menetapkan semula timbunan (menjadikan pemegang lama luput)

Kod sumber dan ujian boleh didapati di [heap](https://github.com/anydb-run/api/tree/main/heap).
