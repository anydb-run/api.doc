# icode/lib

Pustaka teras penjujukan dan penyahjujukan binari berkolom MoonBit, menyasarkan dwi-sasaran Native (LLVM) dan Wasm-GC.

Medan sejenis disusun semula dan dimampatkan mengikut kolom, mengimbangi saiz kecil dengan daya pam tinggi, serta mengekalkan keserasian protokol rantaian little-endian dengan `icode` versi Rust.

## Penilaian prestasi

${ ./bench.md }

## Contoh pemasangan dan penggunaan

Pasang kebergantungan dan alat penjanaan kod:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Dalam `moon.pkg`, import masa jalan (`#icode.*` tergolong dalam ruang nama atribut alat luaran MoonBit, sifar amaran pengkompil):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Tambah penanda `#icode._` pada struktur atau enum, jalankan `icode-gen` untuk menjana kod pengekodan/penyahkodan `*.icode.mbt`, kemudian panggil secara langsung:

```moonbit
// Pengekodan dan penyahkodan terus
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Guna semula penimbal output untuk mengurangkan peruntukan memori
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Hadkan panjang penyahkodan secara tersuai (untuk mengelakkan input rosak berniat jahat)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Antara muka teras

- `encode`：Menjujukkan nilai yang melaksanakan `Encode` kepada aliran bait little-endian yang deterministik
- `encode_with_out`：Menjujukkan data dengan menggunakan semula penimbal `Out`
- `decode`：Menyahkod nilai yang melaksanakan `Decode` menggunakan had lalai; kegagalan akan mencetuskan `IcodeError`
- `decode_with_limit`：Menyahkod dengan menggunakan had panjang kolom tersuai
- `Out::new` / `Out::clear`：Mencipta dan menetapkan semula penimbal pengekodan yang boleh digunakan semula
- `IcodeError`：Enumerasi ralat penyahkodan (termasuk luar julat, pengekodan rosak, kegagalan pengesahan UTF-8, kunci berulang, dll.)
