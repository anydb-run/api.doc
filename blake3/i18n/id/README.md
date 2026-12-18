# blake3

BLAKE3 pustaka hash kriptografi dan verifikasi subpohon Merkle berbasis blok, dengan antarmuka dan perilaku yang kompatibel dengan spesifikasi Rust [b3_tree](https://github.com/u220/b3_tree).

Mendukung hash sekali proses, ringkasan inkremental berbasis aliran, output XOF dengan panjang sembarang, otentikasi pesan berbasis kunci, penurunan kunci dari konteks, pemanggilan balik subhash per blok, serta penggabungan blok secara aliran (`Merger`). Untuk target Native, pustaka ini mendistribusikan ekstensi C yang memanfaatkan ARMv8 NEON dan x86_64 AVX-512F+BW / AVX2 pada saat runtime. Untuk target Wasm, pustaka ini mengaktifkan kompresi paralel SIMD128, sedangkan untuk target Wasm-GC dan JS, pustaka ini menjalankan implementasi register skalar tanpa alokasi.

## Contoh penggunaan

Impor di `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Menghitung ringkasan standar, hash berbasis kunci, serta penggabungan inkremental per blok:

```moonbit
// Hash sekali jalan standar dan hash irisan
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Otentikasi berbasis kunci dan penurunan kunci kontekstual
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Menghasilkan subhash setiap blok sekaligus, untuk melanjutkan proses dari titik jeda dan memverifikasi blok
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Menghitung subhash satu blok data pada offset tertentu secara terpisah, lalu menggabungkannya secara berurutan untuk memulihkan hash akar
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Hash inkremental berbasis aliran, pemanggilan balik subhash per blok, dan penggabungan akar secara aliran:

```moonbit
// Penulisan aliran standar dan output ekstensi (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Menulis data secara aliran dan memicu pemanggilan balik subhash saat mencapai batas blok
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Menggunakan penggabung aliran untuk memasukkan subhash secara berurutan guna memulihkan hash akar
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Deskripsi antarmuka

### Mode ringkasan dasar dan berbasis kunci

- `empty_hash()`: mengembalikan ringkasan BLAKE3 standar untuk input kosong
- `hash(data)`: menghitung ringkasan standar dari `BytesView`
- `hash_xof(data, out_len)`: menghasilkan ringkasan output yang dapat diperluas dengan panjang byte yang ditentukan
- `keyed_hash(key, data)`: menghitung BLAKE3-MAC menggunakan kunci
- `derive_key(context, key_material)`: menurunkan kunci berdasarkan string konteks yang menerapkan pemisahan domain
- `hash_uint64_block(m0, ..., m15, block_len)`: melakukan kompresi tanpa alokasi pada satu blok yang dimuat ke dalam register pesan, lalu mengembalikan 64 bit integer pertama dalam urutan little-endian

### Subpohon blok dan penggabungan paralel

- `hash_with(data, on_block, block_size?)`: menelusuri data dengan ukuran blok yang merupakan pangkat 2, menghasilkan `(offset, block_len, sub_hash)` untuk setiap blok, lalu mengembalikan hash akar
- `hash_blocks(data, block_size?)`: mengembalikan tuple `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: menghitung subhash satu blok data yang sejajar dengan `offset` secara terpisah (atur `is_only = true` jika panjang totalnya tidak melebihi ukuran satu blok)
- `merge_root(hashes)`: menggabungkan subhash setiap blok yang sudah terurut sekaligus untuk memulihkan ringkasan akar
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`, untuk menggabungkan subhash secara inkremental dan berbasis aliran

### Perhitungan inkremental berbasis aliran dan konstanta

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: membangun berbagai jenis hasher berbasis aliran
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: menambahkan data `BytesView` secara inkremental, mengekstrak ringkasan, atau mengatur ulang status
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: konstanta panjang standar
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, dengan menyediakan metode `message()`

## Penilaian kinerja

${ ./bench.md }

Kode sumber evaluasi dan skrip pembuatan grafik tersedia di [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
