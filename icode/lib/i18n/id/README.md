# icode/lib

Pustaka inti serialisasi dan deserialisasi biner berbasis kolom MoonBit, ditargetkan untuk Native (LLVM) dan Wasm-GC.

Medan sejenis disusun ulang dan dikompresi per kolom, menyeimbangkan ukuran kecil dengan throughput tinggi, serta menjaga konsistensi protokol wire little-endian dengan `icode` versi Rust.

## Evaluasi Kinerja

${ ./bench.md }

## Contoh Instalasi dan Penggunaan

Instal dependensi dan alat pembuat kode：

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Impor runtime di `moon.pkg`（`#icode.*` termasuk dalam ruang nama atribut alat eksternal MoonBit, tanpa peringatan kompilator）：

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Tambahkan penanda `#icode._` pada struct atau enum, jalankan `icode-gen` untuk menghasilkan kode pengodean-pengodean `*.icode.mbt`, lalu langsung panggil：

```moonbit
// Penyandian dan pembongkaran langsung
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Gunakan kembali buffer output untuk mengurangi alokasi memori
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Batasi panjang pembongkaran secara kustom (untuk mencegah input jahat yang tidak beraturan)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Antarmuka Inti

- `encode`: Menyandikan nilai yang mengimplementasikan `Encode` menjadi aliran byte little-endian yang deterministik
- `encode_with_out`: Menyandikan dengan menggunakan kembali buffer `Out`
- `decode`: Membongkar nilai yang mengimplementasikan `Decode` dengan batas default; jika gagal, lempar `IcodeError`
- `decode_with_limit`: Membongkar dengan batas panjang kolom yang ditentukan pengguna
- `Out::new` / `Out::clear`: Membuat dan mengatur ulang buffer penyandian yang dapat digunakan kembali
- `IcodeError`: Enum kesalahan pembongkaran (termasuk akses di luar batas, penyandian tidak beraturan, kegagalan validasi UTF-8, kunci duplikat, dll.)
