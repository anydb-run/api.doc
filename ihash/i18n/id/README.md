# ihash

Pustaka hash, XOF, dan aliran kunci yang dapat dilompatkan dengan kecepatan tinggi, berbasis fungsi putaran AES dan lipatan pohon SIMD berlapis, dengan perilaku yang selaras dengan protokol Rust [ihash](https://github.com/u220/ihash) serta menghasilkan output bit yang konsisten di semua target backend.

Target Native menggunakan ARMv8 Crypto AES dan x86_64 AVX-512 VAES / AES-NI (distribusi pada saat runtime, fallback skalar kompatibel dengan prosesor tanpa instruksi perangkat keras), target Wasm mengaktifkan SIMD128 VPERM AES, sedangkan target Wasm-GC dan JS menjalankan T-Table AES tanpa alokasi heap. Pustaka ini menyediakan ringkasan dengan berbagai lebar, `Hasher` untuk hashing inkremental, serta pembaca aliran kunci `Stream` yang mendukung `seek` / `fork`.

## Contoh penggunaan

Masukkan ke dalam `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Hitung ringkasan dengan berbagai lebar bit, lakukan penulisan inkremental, serta turunkan aliran kunci deterministik:

```moonbit
// Hitung ringkasan 64-bit dan 256-bit sekaligus
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Tulis secara inkremental dalam bentuk aliran untuk berbagai skalar dan irisan byte
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Buat aliran kunci yang dapat diposisikan secara acak (seek) dan dicabangkan (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Deskripsi antarmuka

### Perhitungan ringkasan

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: menerima `BytesView` tanpa salinan dan opsional menentukan `seed`, lalu menghitung ringkasan little-endian dengan berbagai lebar
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: antarmuka ringkasan tanpa salinan untuk `FixedArray[Byte]`

### Penulisan inkremental dan aliran kunci

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Penilaian kinerja

${ ./bench.md }

Kode sumber penilaian dan skrip pembuatan grafik dapat dilihat di [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
