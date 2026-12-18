# buf

Pustaka buffer byte yang dapat diskalakan dengan zero-copy, buffer baca streaming dengan jendela geser, serta pembacaan dan penulisan integer big-endian dan little-endian, yang mendukung target Native, Wasm-GC, Wasm, dan JS.

Menggunakan `FixedArray[Byte]` sebagai penyimpanan kontigu tingkat bawah; sisi penulisan `ByteBuf` menyediakan penulisan integer inline dan penulisan ulang di tempat, sedangkan sisi pembacaan `ReadBuf` menyediakan jendela geser dengan waktu linear rata-rata serta pencarian integer, ASCII, UTF-8, dan pembatas baris dengan zero-copy, dan menyusutkan serta mengembalikan memori saat buffer menganggur.

## Contoh penggunaan

Impor di `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Gunakan `ByteBuf` untuk menyusun pesan biner dan menuliskan kembali panjangnya, lalu gunakan `ReadBuf` untuk memparse paket data secara streaming:

```moonbit
// Buat buffer tulis berdasarkan kapasitas yang disarankan, lalu tulis secara berurutan penanda, panjang placeholder, dan payload
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Gunakan buffer baca geser untuk membaca bidang dan pembatas baris secara bertahap
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Deskripsi antarmuka

### Buffer Tulis

- `ByteBuf(capacity?)`: Membuat buffer tulis berdasarkan kapasitas awal opsional
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Mengecek jumlah byte yang telah ditulis, kapasitas tingkat bawah, dan `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Menggunakan kembali buffer, menyesuaikan panjang, atau menyusutkan buffer saat menganggur
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Menambahkan satu byte, potongan array berpanjang tetap, `BytesView`, teks UTF-8, dan integer desimal tanpa alokasi
- `utf8_byte_length(text)`: Menghitung panjang UTF-8 tanpa alokasi yang setara dengan byte yang ditulis oleh `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Menambahkan integer little-endian dan menulis ulang di tempat
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: Menambahkan integer big-endian dan menulis ulang di tempat
- `view()` / `to_bytes()`: Mengembalikan `BytesView` zero-copy dari area yang telah ditulis atau mengekspor `Bytes` yang tidak dapat diubah

### Buffer Baca Geser

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: Membuat buffer baca streaming dengan kapasitas permanen dan batas pemulihan saat menganggur
- `push(chunk)` / `consume(n)` / `clear()`: Menambahkan potongan data, menggeser jendela konsumsi ke depan, serta menyusutkan buffer kembali ke kapasitas permanen saat konsumsi melebihi batas dan kembali ke nol
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: Mengecek jendela yang belum dibaca, mendukung pembacaan berdasarkan indeks, pemotongan tampilan zero-copy, dan ekstraksi byte
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: Membaca integer big-endian dan little-endian tanpa penyalinan
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: Mengurai integer ASCII desimal bertanda tanpa alokasi berdasarkan SWAR, lengkap dengan pemeriksaan overflow
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: Memeriksa ASCII, membandingkan tanpa memedulikan huruf besar-kecil, dan mendekode string dengan zero-copy
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: Mencari posisi satu byte, CRLF, dan baris kosong

### Alat Konversi Buffer Tetap dan Byte Teks

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: Membaca integer pada offset tertentu dalam `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: Pembacaan dan penulisan langsung little-endian untuk `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Konversi dua arah antara byte Latin-1 dan string JS satu byte

## Uji Performa

${ ./bench.md }

Kode sumber evaluasi dan skrip pembuatan grafik dapat dilihat di [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
