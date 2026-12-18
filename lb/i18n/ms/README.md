# lb

Pustaka algoritma imbangan beban dan penarikan balik eksponen yang dilaksanakan sepenuhnya dalam MoonBit, tanpa sebarang dependensi luar, dan menyokong secara serentak kepada sasar Native, Wasm-GC, Wasm dan JS.

Mengasingkan algoritma pusingan berbobot licin, kacau rawak probabiliti satah dan berbobot, serta penarikan balik eksponen terpotong dengan gegaran, tanpa terikat kepada jam sistem atau sumber rawak, memudahkan ujian unit deterministik dan semula guna lintas platform.

## Contoh Penggunaan

Masukkan dalam `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Konfigurasikan perjadual penarikan balik eksponen dan perjadual pusingan berbobot licin:

```moonbit
// Kira lewat sambungan semula pada cubaan ke-attempt, dihadkan oleh had atas dan terapkan strategi gegaran
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Cipta perjadual pusingan berbobot licin berdasarkan berat
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Kira urutan pemindahan ralat untuk cebisan nod calon secara in-place
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoritma dan Ciri-ciri

- `Swrr` menggunakan laluan pantas pusingan kursor masa malar apabila berat semua nod adalah seimbang; apabila berat tidak seimbang, ia mengekalkan taburan licin dan mengelakkan pecahan beruntun pada nod berbobot tinggi
- `Swrr::order_subset`, `uniform_shuffle` dan `weighted_shuffle` semuanya menyokong susun semula in-place berdasarkan julat indeks, tanpa sebarang peruntukan cebisan tambahan
- `Backoff::delay_ms` menggunakan operasi bit untuk memotong had atas dan aritmetik `Int64` untuk mencegah pelimpahan anjakan, menyokong gegaran `None`, `Full` dan `Equal`

## Penerangan Antara Muka

### Penarikan Balik Eksponen Terpotong

- `Jitter`: senarai keadaan corak gegaran (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: bina konfigurasi dan kira nombor milisaat penarikan balik

### Pusingan Berbobot Licin dan Kacau

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: bina dan tetapkan semula keadaan perjadual
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: pilih nod seterusnya atau tetapkan urutan keutamaan untuk cebisan calon
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: kacau berbobot satah dan berbobot tanpa pengembalian

### Jenis Ralat

- `LbError`: mengandungi `InvalidBackoff` dan `InvalidWeights`, menyediakan kaedah `message()`

Sumber kod dan ujian boleh dilihat di [lb](https://github.com/anydb-run/api/tree/main/lb).
