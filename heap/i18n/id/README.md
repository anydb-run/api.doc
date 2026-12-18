# heap

Pustaka heap minimum biner generik dan heap minimum terindeks yang diimplementasikan sepenuhnya dengan MoonBit, tanpa dependensi eksternal, serta mendukung target Native, Wasm-GC, Wasm, dan JS.

`MinHeap` menyediakan antrean prioritas ringan dan konstruksi heap Floyd dalam waktu linear, sedangkan `IndexedHeap` mendukung penghapusan dan pembaruan prioritas elemen apa pun dalam waktu logaritmik melalui `Handle` yang dilengkapi verifikasi generasi dan era, sehingga cocok untuk penjadwalan timer asinkron dan penyingkiran koneksi yang tidak aktif.

## Contoh penggunaan

Impor di `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

Menggunakan heap minimum biasa dan heap minimum terindeks yang dapat dihapus serta diubah secara dinamis:

```moonbit
// Membangun heap secara in-place dalam waktu linear dan mengeluarkan elemen terkecil
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Menggunakan IndexedHeap untuk mengelola handle tugas yang prioritasnya dapat dibatalkan atau disesuaikan kapan saja
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Desain dan fitur

- Penurunan ke bawah dan kenaikan ke atas menggunakan perpindahan lubang untuk mengurangi jumlah penulisan ulang array pada setiap pertukaran
- `IndexedHeap` menggunakan tumpukan slot kosong untuk memanfaatkan kembali penyimpanan internal, serta langsung mengosongkan referensi saat elemen dihapus agar dapat direklamasi oleh GC
- `Handle` membawa generasi slot dan era pengosongan untuk mencegah handle yang sudah dihapus atau dikosongkan secara tidak sengaja memanipulasi entri yang baru ditulis

## Deskripsi antarmuka

### Heap minimum generik

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: membuat heap kosong berdasarkan `Compare` atau pembanding kustom
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: membangun heap dalam waktu linear
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: operasi memasukkan ke heap, mengeluarkan dari heap, dan mengganti puncak heap melalui satu kali penurunan ke bawah

### Heap minimum terindeks

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: membuat heap minimum terindeks
- `push(val)`: menyisipkan elemen dan mengembalikan `Handle` tak transparan yang dapat digunakan untuk menemukan elemennya
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: menanyakan atau mengeluarkan entri terkecil
- `remove(handle)` / `update(handle, val)`: menghapus atau memperbarui simpul berdasarkan handle dalam waktu logaritmik dan menyusun ulang urutan heap; mengembalikan `None` jika handle sudah tidak valid
- `length()` / `is_empty()` / `clear()`: menanyakan jumlah elemen serta mengosongkan dan mengatur ulang heap (sehingga handle lama menjadi tidak valid)

Kode sumber dan pengujian tersedia di [heap](https://github.com/anydb-run/api/tree/main/heap).
