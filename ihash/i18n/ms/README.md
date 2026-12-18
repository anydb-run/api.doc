# ihash

Perpustakaan hash berkelajuan tinggi, XOF, dan aliran kunci boleh lompat yang berasaskan fungsi pusingan AES serta lipatan pepohon SIMD berbilang lapisan; kelakuan selaras dengan protokol Rust [ihash](https://github.com/u220/ihash), dan output bit konsisten merentasi semua sasaran backend.

Sasaran Native menggunakan ARMv8 Crypto AES dan x86_64 AVX-512 VAES / AES-NI (pembahagian pada masa jalanan, fallback skalar untuk pemproses tanpa arahan perkakasan), sasaran Wasm mengaktifkan SIMD128 VPERM AES, dan sasaran Wasm-GC serta JS menjalankan T-Table AES tanpa pengagihan heap; menyediakan ringkasan pelbagai lebar, hash inkremental melalui `Hasher`, serta pembaca aliran kunci `Stream` yang menyokong `seek` / `fork`.

## Contoh penggunaan

Masukkan dalam `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Kira ringkasan berbilang lebar, tulis secara inkremental, dan hasilkan aliran kunci deterministik:

```moonbit
// Kira ringkasan 64 bit dan 256 bit sekali gus
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Tulis secara aliran inkremental untuk pelbagai skalar dan hirisan bait
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Cipta aliran kunci yang boleh diposisikan secara rawak (seek) dan dicabangkan (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Penerangan antara muka

### Pengiraan ringkasan

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: menerima `BytesView` tanpa salinan dan membenarkan `seed` pilihan, lalu mengira ringkasan little-endian dengan lebar yang berbeza
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: antara muka ringkasan tanpa salinan untuk `FixedArray[Byte]`

### Penulisan inkremental dan aliran kunci

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Penilaian prestasi

${ ./bench.md }

Kod sumber penilaian dan skrip plot boleh didapati di [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
