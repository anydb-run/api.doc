# hix/gen

Generator kode RPC `hix` yang secara otomatis menghasilkan kode distribusi rute MoonBit dan stub panggilan JS/TS front-end dari kode sumber API sisi server.

Memindai antarmuka `pub async fn` MoonBit dan tipe data `#icode._` di direktori yang ditentukan, secara otomatis mengalokasikan dan menyimpan ID fungsi numerik yang stabil (mempertahankan placeholder fungsi yang telah dihapus), serta menghasilkan kode/penyandi `icode`, adaptor `RpcHandler` sisi server, dan deklarasi tipe front-end.

Lihat [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) untuk runtime sisi server, dan [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) untuk definisi protokol.

## Cara Menjalankan

Alat ini hanya dapat dibangun dan dijalankan untuk target Native; gunakan parameter baris perintah untuk menentukan direktori pemindaian dan jalur keluaran:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Penjelasan parameter baris perintah yang umum digunakan:

- `--api <dir>`: Direktori akar grup API yang akan dipindai, defaultnya `api`
- `--gen <dir>`: Direktori keluaran untuk kode distribusi MoonBit yang dihasilkan, defaultnya `gen`
- `--js <dir>`: Direktori untuk kode klien JS dan `.d.ts` yang dihasilkan, defaultnya `web/ui`
- `--pkg-prefix <mod/path>`: Awalan modul lengkap untuk paket grup API (wajib diisi, misalnya `anydb/api/demo/app/api`)
- `--write-pkg`: Memaksa penulisan ulang `<gen>/moon.pkg` (defaultnya hanya membuat file tersebut jika belum ada)
- `-h` / `--help`: Menampilkan bantuan penggunaan baris perintah

## Konvensi Pemindaian dan Hasil

### Peran Parameter yang Dikenali

Generator secara otomatis menyuntikkan konteks runtime atau mendekode parameter dari jalur berdasarkan tipe parameter `pub async fn`:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: Menyuntikkan konteks permintaan serta handle penulisan header respons/Cookie (menandai `writes_head: true` secara otomatis saat `SetCookie` atau `SetHeader` dideklarasikan)
- `@core.StreamTx[T]`: Menandai fungsi sebagai endpoint streaming (`is_stream: true`) dan membungkus pengirim streaming
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: Menyuntikkan ekstraktor asinkron sesuai kebutuhan dan menghasilkan binding autentikasi atau kode verifikasi yang sesuai di front-end
- Parameter reguler lainnya: Diproses sebagai parameter masuk dari jalur dan menghasilkan dekoder `icode` yang sesuai

### Penjelasan File yang Dihasilkan

- `<api>/<group>/*.icode.mbt`: Menghasilkan kode/penyandi untuk tipe yang ditandai `#icode._` dalam kode sumber API
- `<gen>/func.mbt`: Menyimpan pemetaan konstanta `FUNC_<GROUP>_<FUNC>` dan komentar placeholder riwayat `// removed: ...`
- `<gen>/<group>.mbt` dan `<gen>/<group>.icode.mbt`: Implementasi `RpcHandler`, konstruktor layanan, dan dekoder multi-parameter untuk setiap grup
- `<gen>/mount.mbt` dan `<gen>/moon.pkg`: Fungsi `mount` untuk memasang semua rute `PUT /<group>` sekaligus, serta daftar dependensi paket
- `<js>/<Group>.hix/api.js` dan `api.d.ts`: Output front-end per grup yang berisi kode/penyandi `icode` dan antarmuka panggilan
