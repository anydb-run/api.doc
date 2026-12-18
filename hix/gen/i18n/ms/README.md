# hix/gen

Penjana kod RPC `hix`, menjana kod pengagihan laluan MoonBit dan rangka panggilan JS/TS bahagian hadapan secara automatik daripada kod sumber API bahagian pelayan.

Imbas antara muka `pub async fn` dan jenis data `#icode._` dalam direktori yang ditentukan, agihkan dan simpan secara berterusan ID fungsi berangka yang stabil (dengan mengekalkan penanda tempat bagi fungsi yang telah dipadam), sekaligus menghasilkan pengekod/penyahkod `icode`, penyesuai `RpcHandler` bahagian pelayan dan pengisytiharan jenis bahagian hadapan.

Untuk masa jalan bahagian pelayan, lihat [hix/core](https://github.com/anydb-run/api/tree/main/hix/core); untuk definisi protokol, lihat [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Cara menjalankan

Alat ini hanya dibina dan dijalankan untuk sasaran Native. Gunakan parameter baris perintah untuk menentukan direktori imbasan dan laluan output:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Penerangan parameter baris perintah biasa:

- `--api <dir>`: direktori akar kumpulan API yang akan diimbas, lalai ialah `api`
- `--gen <dir>`: direktori output untuk kod pengagihan MoonBit yang dijana, lalai ialah `gen`
- `--js <dir>`: direktori untuk kod klien JS dan `.d.ts` yang dijana, lalai ialah `web/ui`
- `--pkg-prefix <mod/path>`: awalan modul penuh bagi pakej kumpulan API (wajib diisi, contoh `anydb/api/demo/app/api`)
- `--write-pkg`: paksa tulis semula `<gen>/moon.pkg` (lalai hanya menciptanya jika fail tersebut tidak wujud)
- `-h` / `--help`: papar penerangan penggunaan baris perintah

## Konvensyen imbasan dan hasil

### Peranan parameter yang dikenal pasti

Penjana menyuntik konteks masa jalan atau menyahkod parameter dalam talian secara automatik berdasarkan jenis parameter `pub async fn`:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: suntik konteks permintaan serta pemegang penulisan pengepala respons/Cookie (pengisytiharan `SetCookie` atau `SetHeader` akan menandakan `writes_head: true` secara automatik)
- `@core.StreamTx[T]`: tandakan fungsi sebagai titik akhir penstriman (`is_stream: true`) dan bungkus penghantar penstriman
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: suntik pengekstrak asinkron mengikut keperluan dan hasilkan ikatan pengesahan atau kod pengesahan yang sepadan di bahagian hadapan
- Parameter biasa yang lain: diproses sebagai input dalam talian dan penjana akan menghasilkan penyahkod `icode` yang sepadan

### Penerangan fail yang dijana

- `<api>/<group>/*.icode.mbt`: hasilkan pengekod/penyahkod untuk jenis yang ditandakan `#icode._` dalam kod sumber API
- `<gen>/func.mbt`: simpan secara berterusan pemetaan pemalar `FUNC_<GROUP>_<FUNC>` dan komen penanda tempat sejarah `// removed: ...`
- `<gen>/<group>.mbt` dan `<gen>/<group>.icode.mbt`: pelaksanaan `RpcHandler`, pembina perkhidmatan dan penyahkod berbilang parameter bagi setiap kumpulan
- `<gen>/mount.mbt` dan `<gen>/moon.pkg`: fungsi `mount` yang memasang semua laluan `PUT /<group>` dengan satu klik, serta senarai kebergantungan pakej
- `<js>/<Group>.hix/api.js` dan `api.d.ts`: hasilkan pengekod/penyahkod `icode` dan antara muka panggilan bahagian hadapan mengikut kumpulan
