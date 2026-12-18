# icode-gen

Alat baris perintah penjanaan kod statik untuk `anydb/icode`, berdasarkan sintaks rasmi `moonbitlang/parser` untuk menghurai atribut luaran `#icode.*` dan menjana kod pengekodan/penyahkodan tanpa pantulan.

## Pemasangan

```bash
moon install anydb/icode/icode-gen
```

Secara lalai, dipasang ke `~/.moon/bin/icode-gen`.

## Penggunaan baris perintah

Laksanakan di direktori akar projek atau direktori yang ditentukan:

```bash
# Imbas direktori semasa dan jana atau kemas kini `*.icode.mbt`
icode-gen

# Imbas hanya pakej atau fail yang ditentukan
icode-gen src/model.mbt lib/

# Semak sama ada fail yang dijana masih terkini (sesuai untuk CI; jika lapuk, kembalikan kod keluar bukan sifar)
icode-gen --check
```

## Konfigurasi dan anotasi

Dalam direktori pakej yang menggunakan `#icode.*`, konfigurasikan `moon.pkg` (atribut alat luaran dua bahagian ini secara semula jadi bebas amaran, tidak perlu menyenyapkan sebarang amaran pengkompil):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` akan membaca secara automatik `@alias` dalam `moon.pkg` di direktori pakej (lalai ialah `@icode`; jika `"anydb/icode/lib"` diimport terus tanpa alias, `@lib` akan digunakan).

Anotasi jenis dan medan yang disokong:

- `#icode._`: Menjana pengekod dan penyahkod secara serentak
- `#icode.encode` / `#icode.decode`: Menjana logik pengekodan atau penyahkodan sahaja (boleh ditanda secara berasingan atau gabungan)
- `#icode.default` (ditanda pada struktur atau medan akhir): Membolehkan isian medan akhir yang hilang dengan `Default::default()` semasa menyahkod data lama
- `#icode.default(expr)` (ditanda pada medan): Medan yang hilang dipulakan dengan ungkapan lalai tersuai
- `#icode.skip`: Melangkau penserialan dan nyahserialan bagi medan ini

## Peraturan imbasan direktori

`icode-gen` hanya memproses kod sumber `.mbt` biasa, melangkau `*.icode.mbt`, `*_test.mbt` serta `*_wbtest.mbt`. Semasa mengimbas, ia secara automatik melangkau direktori binaan, kebergantungan dan tersembunyi berikut, serta tidak mengikuti pautan simbolik bagi mengelakkan ralat pautan terampai:

- Semua direktori yang bermula dengan `.` (seperti `.git`, `.mooncakes`, `.repos`, `.agents`)
- Direktori simbol nyahpepijat `_build`, `target`, `node_modules`, `doc`, `_tmpl` serta `*.dSYM`
