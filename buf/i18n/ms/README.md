# buf

Pustaka penyangkalan bait boleh skala tanpa salinan, penyangkalan bacaan strim gelongsor, dan pembacaan-tulisan integer big-endian/little-endian, yang menyokong serentak sasaran Native, Wasm-GC, Wasm dan JS.

Menggunakan `FixedArray[Byte]` sebagai storan berterusan peringkat bawah; `ByteBuf` di sisi tulisan menyediakan penulisan integer dalam talian dan penulisan semula di tempat, manakala `ReadBuf` di sisi pembacaan menyediakan tetingkap gelongsor masa linear purata serta carian tanpa salinan untuk integer, ASCII, UTF-8 dan pemisah baris, dan mengecilkan saiz serta memulangkan memori apabila jatuh ke keadaan tidak aktif.

## Contoh penggunaan

Masukkan dalam `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Gunakan `ByteBuf` untuk membina mesej binari dan menulis semula panjangnya, serta gunakan `ReadBuf` untuk menghurai paket data secara penstriman:

```moonbit
// Cipta penyangkalan tulis berdasarkan petunjuk kapasiti, tulis pengecam, panjang tempat letak dan beban secara berurutan
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Gunakan penyangkalan bacaan gelongsor untuk membaca medan dan pemisah baris secara beransur
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Penerangan antara muka

### Penyangkalan tulis

- `ByteBuf(capacity?)`: Mencipta penyangkalan tulis berdasarkan kapasiti awal yang boleh dipilih
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Menyemak bilangan bait yang telah ditulis, kapasiti peringkat bawah dan `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Mengguna semula penyangkalan, melaraskan panjang atau mengecilkan saiz apabila tidak aktif
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Menambah satu bait, cebisan tatasusunan panjang tetap, `BytesView`, teks UTF-8 dan integer perpuluhan tanpa peruntukan
- `utf8_byte_length(text)`: Mengira panjang UTF-8 tanpa peruntukan yang sepadan dengan bilangan bait `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Menambah integer little-endian dan penulisan semula di tempat
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: Menambah integer big-endian dan penulisan semula di tempat
- `view()` / `to_bytes()`: Mengembalikan `BytesView` tanpa salinan bagi julat yang telah ditulis atau mengeksport `Bytes` tidak boleh diubah

### Penyangkalan bacaan gelongsor

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: Mencipta penyangkalan bacaan strim dengan kapasiti kekal dan had pemulihan apabila tidak aktif
- `push(chunk)` / `consume(n)` / `clear()`: Menambah cebisan baharu, menggerakkan tetingkap penggunaan ke hadapan, dan mengecilkan saiz kembali ke kapasiti kekal selepas penggunaan melebihi had dan diset semula
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: Menyemak tetingkap yang belum dibaca, menyokong pembacaan berdasarkan indeks, pemotongan pandangan tanpa salinan dan pengekstrakan bait
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: Membaca integer big-endian dan little-endian tanpa salinan
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: Penghuraian integer ASCII perpuluhan bertanda tanpa peruntukan berasaskan SWAR dengan pengesahan limpahan
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: Pengesahan ASCII tanpa salinan, perbandingan tanpa mengira huruf besar-kecil dan penyahkodan rentetan
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: Mencari kedudukan satu bait, CRLF dan pemisah baris kosong

### Alat penyangkalan tetap dan penukaran bait teks

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: Membaca integer pada ofset yang ditentukan dalam `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: Bacaan-tulisan langsung little-endian untuk `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Penukaran dua hala antara bait Latin-1 dan rentetan JS satu bait

## Penilaian prestasi

${ ./bench.md }

Kod sumber penilaian dan skrip lukisan graf boleh didapati di [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
