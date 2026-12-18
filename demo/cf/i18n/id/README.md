# demo/cf

Contoh backend untuk menjalankan RPC biner dan antarmuka CAPTCHA melalui Wasm-GC di Cloudflare Workers, berbasis [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), serta mendeteksi node PostgreSQL dan Valkey lewat `cloudflare:sockets` (tidak meng-host file statis).

Permintaan dinamis masuk ke koresin MoonBit melalui jembatan callback non-JSPI, mewujudkan routing bisnis yang konsisten dengan entri native beserta failover multi-node.

Untuk integrasi frontend (misal `Captcha.hix`), jalankan `bun dev` di `~/rs/any/webc`, digunakan bersama `bun demo/cf/dev.js` yang defaultnya memantau port `18762`.

## Arsitektur dan Penggunaan Ulang

- Pustaka adaptasi probe lintas target [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): mengenkapsulasi logika parsing `PG_URL` dan `VK_URL` serta deteksi multi-node, untuk dipanggil bersama oleh contoh ini dan [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Perekat entri [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): saat modul diinisialisasi, mendaftarkan `@cf_sock.init_cf_sockets()`, `@demo_db.register()`, serta pabrik perutean, lalu mengekspor `cf_on` dan `http_start` ke host
- Entripoint jembatan socket [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): memuatkan `cloudflare:sockets` di atas dasar jembatan HTTP murni, dengan [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) meneruskan permintaan langsung ke lapisan jembatan
- Skrip umum dan alat bantu pengujian: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) bertanggung jawab atas penyandian-penyandian ulang bingkai biner dan parsing identifikasi fungsi, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) menyusun direktori eksekusi `workerd`, sedangkan [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) menyediakan layanan simulasi lokal

## Optimalisasi Kinerja dan Ukuran

- Instruksi SIMD128 di-inline: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) mengaktifkan [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) pada target `wasm` dan `wasm-gc`, serta mempercepat pengambilan byte buffer menggunakan instruksi vektor `@simd`
- Prasetel optimalisasi terpadu: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) dan [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) mengelola set fitur yang didukung Cloudflare Workers, lalu diaktifkan secara default oleh [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) dan [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js)
- Keseimbangan antara pemotongan rilis dan debugging: build Release mengaktifkan `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz`, serta `--strip-*` untuk menghapus segmen debugging; build Debug menggunakan `-O1 -g` untuk mempertahankan simbol debugging, dan skrip mendukung penimpaan tingkat optimalisasi melalui `--opt`
- Optimalisasi string saat penautan: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) mengaktifkan `use-js-builtin-string` dan `imported-string-constants`, yang bekerja sama dengan `wasm_esm_integration_builtins` untuk mengurangi ukuran jembatan string

## Penjelasan Konfigurasi

- Nama Worker target: ekspor `CF_NAME` dari `demo/cf/conf/cf/CF.js` lokal, atau timpa melalui variabel lingkungan `CF_WORKER_NAME`; jika tidak dikonfigurasi, akan kembali ke [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Kredensial antarmuka: ekspor `CF_TOKEN` dan `CF_ID` dari `~/.config/token/cf.js`
- Deteksi database dan cache: atur `PG_URL` dan `VK_URL` di `demo/cf/conf/cf/env.js` atau melalui variabel lingkungan; untuk beberapa node setara, pisahkan dengan koma Inggris. [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) akan mengenali nilainya sebagai `secret_text` untuk diunggah dan diikat

```sh
# Contoh string koneksi multi-node
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Menjalankan dan menerapkan

```sh
# Jalankan uji end-to-end yang mencakup demo/native dan demo/cf (memverifikasi SIMD128, RPC, CAPTCHA, dan failover)
bun test ./demo/test.js

# Mulai layanan dev workerd lokal (default memantau http://127.0.0.1:18762)
bun demo/cf/dev.js

# Kompilasi artefak dengan tingkat optimisasi Debug dan Release secara terpisah
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Paketkan dan optimalkan, unggah ke Cloudflare Workers, lalu jalankan verifikasi online
bun demo/cf/dist.js
```
