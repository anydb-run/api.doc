# demo/cf

Contoh latar belakang yang menjalankan antara muka RPC binari dan captcha berdasarkan [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) pada Wasm-GC Cloudflare Workers, serta mengesan nod PostgreSQL dan Valkey melalui `cloudflare:sockets` (tidak menghost fail statik).

Permintaan dinamik memasuki co-rutin MoonBit melalui jambatan callback bukan JSPI, melaksanakan penjalanan semula perniagaan yang konsisten dengan pintu masuk asli serta pembalihan kecacatan multi-nod.

Untuk penyelarasan percubaan hadapan (contohnya `Captcha.hix`), sila jalankan `bun dev` di `~/rs/any/webc`, digabungkan dengan `bun demo/cf/dev.js` yang secara lalai mendengar port `18762`.

## Seni bina dan penggunaan semula

- Pustaka penyesuaian prob berbilang sasaran [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): membungkus logik penghuraian `PG_URL` dan `VK_URL` serta pengesanan berbilang nod, untuk digunakan bersama oleh contoh ini dan [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Gam titik masuk [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): mendaftar `@cf_sock.init_cf_sockets()`, `@demo_db.register()` dan kilang penghalaan semasa pemulaan modul, serta mengeksport `cf_on` dan `http_start` kepada hos
- Pintu masuk jambatan soket [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): melampirkan `cloudflare:sockets` di atas asas jambatan HTTP tulen, dengan [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) meneruskan permintaan terus ke lapisan jambatan
- Skrip umum dan bantuan ujian: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) bertanggungjawab untuk pengekodan dan penyahkodan bingkai binari serta penghuraian pengecam fungsi; [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) menyusun direktori pelaksanaan `workerd`; [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) menyediakan perkhidmatan simulasi tempatan

## Pengoptimuman prestasi dan saiz

- Arahan SIMD128 dalam talian: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) mengaktifkan [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) untuk sasaran `wasm` dan `wasm-gc`, lalu mempercepat carian bait penimbal dengan arahan vektor `@simd`
- Tetapan awal pengoptimuman bersepadu: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) dan [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) menyelenggara set ciri yang disokong oleh Cloudflare Workers, manakala [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) dan [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) mengaktifkannya secara lalai
- Keseimbangan pemotongan pelepasan dan penyahpepijatan: Binaan Release mengaktifkan `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` dan `--strip-*` untuk menyingkirkan segmen penyahpepijatan; binaan Debug menggunakan `-O1 -g` untuk mengekalkan simbol penyahpepijatan, skrip menyokong `--opt` untuk mengatasi tahap pengoptimuman
- Pengoptimuman rentetan semasa pautan: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) mengaktifkan `use-js-builtin-string` dan `imported-string-constants`, digandingkan dengan `wasm_esm_integration_builtins` untuk mengurangkan saiz jambatan rentetan

## Penerangan konfigurasi

- Nama Worker sasaran: Eksport `CF_NAME` dalam fail tempatan `demo/cf/conf/cf/CF.js`, atau timpa melalui pemboleh ubah persekitaran `CF_WORKER_NAME`; jika tidak dikonfigurasikan, kembali kepada [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Kredensial antara muka: Eksport `CF_TOKEN` dan `CF_ID` dalam `~/.config/token/cf.js`
- Penderiaan pangkalan data dan cache: Tetapkan `PG_URL` dan `VK_URL` di `demo/cf/conf/cf/env.js` atau pemboleh ubah persekitaran; untuk beberapa nod setara, pisahkan dengan koma Inggeris. [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) akan mengenal pastinya sebagai `secret_text` untuk ikatan muat naik

```sh
# Contoh rentetan sambungan berbilang nod
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Jalankan dan Guna

```sh
# Jalankan ujian hujung-ke-hujung yang merangkumi demo/native dan demo/cf (memeriksa SIMD128, RPC, captcha dan pembalihan kecacatan)
bun test ./demo/test.js

# Mula perkhidmatan pembangunan workerd tempatan (secara lalai mendengar http://127.0.0.1:18762)
bun demo/cf/dev.js

# Kompil hasil dengan tahap pengoptimuman Debug dan Release secara berasingan
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Pek dan optimumkan, muat naik dan guna ke Cloudflare Workers, kemudian jalankan pengesahan dalam talian
bun demo/cf/dist.js
```
