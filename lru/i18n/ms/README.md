# lru

Pustaka cache LRU generik berprestasi tinggi yang dilaksanakan sepenuhnya dalam MoonBit, menyokong sasaran Native dan Wasm-GC.

Menggunakan reka bentuk tatasusunan indeks statik yang digabungkan dengan indeks senarai berantai dua hala serta senarai berantai pemulihan slot kosong; selepas pra-panasan, operasi baca, tulis dan penyingkiran semuanya selesai dalam masa purata malar tanpa peruntukan objek nod yang kerap; apabila item disingkirkan, dipadam atau kapasiti dikurangkan, rujukan kunci-nilai akan dikosongkan secara automatik supaya GC dapat memulihkannya dengan segera.

## Contoh penggunaan

Masukkan dalam `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Cipta cache dengan kapasiti tetap, tingkatkan kadar padanan semasa pertanyaan, dan tempah slot penyingkiran secara eksplisit:

```moonbit
// Cipta cache dengan had kapasiti dan tulis pasangan kunci-nilai
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Bacaan yang padan akan memindahkannya ke hujung yang paling baru digunakan, manakala `peek` mengekalkan susunan asal
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Sebelum menulis item baharu, item yang paling lama tidak digunakan boleh disingkirkan terlebih dahulu untuk menggabungkan kos pembersihan luaran
let pre_evict = cache.evict_if_full()
```

## Reka bentuk dan prestasi

- Pada peringkat bawah, indeks integer digunakan sebagai ganti penunjuk heap untuk menyelenggara senarai berantai dua hala, sekali gus mengurangkan tekanan imbasan GC dan meningkatkan keter setempat cache.
- Gabungan senarai berantai slot kosong dengan indeks `Map[K, Int]` membolehkan `get`, `put` dan `remove` semuanya mencapai kerumitan masa malar.
- Menyediakan `evict_if_full()` dan `pop_lru()`, membolehkan lapisan atasan (seperti cache pernyataan pra-kompil PostgreSQL) menggabungkan mesej penutupan pernyataan ke dalam satu ulang-alik rangkaian yang sama semasa penyingkiran berlaku.
- Menyokong pelarasan kapasiti secara dinamik semasa masa jalan (`resize`) serta mod nyahaktifan dengan kapasiti sifar.

## Penerangan antara muka

### Pembinaan dan pertanyaan kapasiti

- `Lru(capacity)`: Membina cache berdasarkan bilangan item maksimum; kapasiti yang tidak positif akan menyahaktifkan tingkah laku cache secara automatik.
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: Menyoal atau mengurangkan kapasiti secara dinamik; apabila had maksimum dicapai, senarai item yang disingkirkan akan dikembalikan mengikut susunan LRU.

### Operasi baca, tulis dan penyingkiran

- `get(key)` / `peek(key)` / `contains(key)`: Mencari item; hanya `get` yang akan mengemas kini susunan penggunaan terkini.
- `peek_mru()` / `peek_lru()`: Melihat item di hujung hadapan dan belakang tanpa mengubah susunan.
- `iter()`: Menelusuri pasangan kunci-nilai mengikut susunan daripada yang paling baru digunakan kepada yang paling lama tidak digunakan.
- `put(key, val)` / `get_or_insert(key, init)`: Menulis atau memulakan secara tangguh; apabila kapasiti penuh, pasangan kunci-nilai lama yang disingkirkan akan dikembalikan.
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: Menyingkirkan item secara tepat, memadam satu item atau menetapkan semula storan dalaman.

Kod sumber dan ujian boleh didapati di [lru](https://atomgit.com/anydb/api/tree/main/lru).
