# blake3

Library hash kriptografi dan pengesahan subt pokok Merkle berblok BLAKE3, antara muka dan tingkah laku serasi dengan spesifikasi Rust [b3_tree](https://github.com/u220/b3_tree).

Mendokong hash sekali jalan, ringkasan aliran incremental, output lanjutan panjang sebarang XOF, pengesahan mesej berkekunci, terbitan kekunci konteks, balikan subhash setiap blok dan penyepaduan aliran berblok (`Merger`), pada sasaran Native gunakan pengembangan C pengagihan masa larian ARMv8 NEON dan x86_64 AVX-512F+BW / AVX2, pada sasaran Wasm gunakan mampatan selari SIMD128, pada sasaran Wasm-GC dan JS jalankan pelaksanaan register skalar sifar alokasi.

## Contoh penggunaan

Masukkan dalam `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Kira ringkasan standard, hash kekunci dan penyepaduan incremental berblok:

```moonbit
// Hasi sekali guna standard dan hasi hirisan
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Pengesahan berkey dan terbitan key konteks
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Output subhash setiap blok sekali jalan, digunakan untuk sambungan checkpoint dan pengesahan berblok
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Kira subhash blok data tunggal di kedudukan anjakan secara bebas, kemudian sepadu mengikut urutan bagi memulihkan hash akar
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Hash aliran incremental, balikan subhash setiap blok dan penyepaduan akar aliran:

```moonbit
// Penulisan penstriman standard dan output lanjutan (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Tulis secara aliran dan aktifkan balikan subhash di sempadan blok
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Gunakan penyepadu aliran untuk menolak subhash mengikut urutan bagi memulihkan hash akar
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Penerangan antara muka

### Mod ringkasan asas dan berkey

- `empty_hash()`: mengembalikan ringkasan BLAKE3 standard yang sepadan dengan input kosong
- `hash(data)`: mengira ringkasan standard `BytesView`
- `hash_xof(data, out_len)`: Menghasilkan ringkasan output lanjutan dengan panjang bait yang ditentukan
- `keyed_hash(key, data)`: mengira BLAKE3-MAC menggunakan kekunci
- `derive_key(context, key_material)`: menerbitkan kekunci berdasarkan teks konteks pemisahan domain
- `hash_uint64_block(m0, ..., m15, block_len)`: menjalankan mampatan sifar alokasi pada blok tunggal yang dimuatkan ke register mesej dan mengembalikan integer 64 bit pertama dalam susunan little-endian

### Subt pokok berblok dan penyepaduan selari

- `hash_with(data, on_block, block_size?)`: melalui saiz blok kuasa 2 dan output `(offset, block_len, sub_hash)` setiap blok, kemudian mengembalikan hash akar
- `hash_blocks(data, block_size?)`: mengembalikan tupel `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: mengira subhash data blok tunggal di kedudukan sejajar `offset` secara bebas (tetap `is_only = true` apabila jumlah panjang tidak melebihi satu blok)
- `merge_root(hashes)`: menyepadu subhash setiap blok yang tersusun secara berurutan bagi memulihkan ringkasan akar sekali jalan
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`, penyepaduan incremental aliran subhash

### Pengiraan tikaan penstriman dan pemalar

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: membina pelbagai jenis hasher aliran
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: menambah data `BytesView` secara incremental, mengekstrak ringkasan atau menetapkan semula keadaan
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: pemalar panjang standard
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, menyediakan kaedah `message()`

## Penilaian prestasi

${ ./bench.md }

Sumber kod penilaian dan skrip plot boleh dilihat di [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
