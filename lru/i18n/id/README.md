# lru

Pustaka cache LRU generik berperforma tinggi yang diimplementasikan sepenuhnya dalam MoonBit, sekaligus mendukung target Native dan Wasm-GC.

Mengadopsi desain array indeks statis yang dipadukan dengan indeks linked list dua arah beserta linked list pemulihan slot kosong. Setelah pemanasan, operasi baca, tulis, dan penghapusan selesai dalam waktu konstan rata-rata tanpa alokasi objek node yang sering; saat entri dihapus, disingkirkan, atau kapasitas dikurangi, referensi kunci-nilai dikosongkan secara otomatis agar GC dapat segera memulihkannya.

## Contoh penggunaan

Impor di `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Buat cache berkapasitas tetap, periksa kecocokan untuk mempromosikan, serta cadangkan slot penghapusan secara eksplisit:

```moonbit
// Buat cache dengan batas kapasitas dan tulis pasangan kunci-nilai
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Baca yang cocok akan memindahkannya ke ujung penggunaan terbaru, sedangkan `peek` mempertahankan urutan semula
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Sebelum menulis entri baru, entri yang paling lama tidak digunakan dapat dihapus terlebih dahulu untuk menggabungkan biaya pembersihan eksternal
let pre_evict = cache.evict_if_full()
```

## Desain dan performa

- Di lapisan bawah, indeks integer menggantikan pointer heap untuk mengelola linked list dua arah, sehingga mengurangi beban pemindaian GC dan meningkatkan lokalitas cache.
- Linked list slot kosong yang bekerja bersama indeks `Map[K, Int]` membuat `get`, `put`, dan `remove` semuanya berkompleksitas waktu konstan.
- Menyediakan `evict_if_full()` dan `pop_lru()`, yang memungkinkan lapisan atas (seperti cache pernyataan pra-kompilasi PostgreSQL) menggabungkan pesan penutupan pernyataan ke dalam satu putaran jaringan yang sama saat penghapusan terjadi.
- Mendukung penyesuaian kapasitas secara dinamis saat runtime (`resize`) serta mode nonaktif dengan kapasitas nol.

## Deskripsi antarmuka

### Konstruksi dan pemeriksaan kapasitas

- `Lru(capacity)`: Membuat cache berdasarkan jumlah entri maksimum; kapasitas tidak positif akan menonaktifkan perilaku cache secara otomatis.
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: Memeriksa atau mengurangi kapasitas secara dinamis; saat batas tercapai, mengembalikan daftar entri yang dihapus berdasarkan urutan LRU.

### Operasi baca, tulis, dan penghapusan

- `get(key)` / `peek(key)` / `contains(key)`: Mencari entri; hanya `get` yang memperbarui urutan penggunaan terbaru.
- `peek_mru()` / `peek_lru()`: Melihat entri di awal dan akhir tanpa mengubah urutan.
- `iter()`: Menelusuri pasangan kunci-nilai dari yang paling baru digunakan hingga yang paling lama tidak digunakan.
- `put(key, val)` / `get_or_insert(key, init)`: Menulis atau menginisialisasi secara tertunda; saat kapasitas penuh, mengembalikan pasangan kunci-nilai lama yang dihapus.
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: Menghapus secara spesifik, menghapus satu entri, atau mengatur ulang penyimpanan internal.

Kode sumber dan pengujian dapat dilihat di [lru](https://atomgit.com/anydb/api/tree/main/lru).
