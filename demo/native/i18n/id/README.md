# demo/native

Titik masuk backend HTTP native untuk aplikasi contoh, menyediakan perutekan antarmuka RPC biner, endpoint kode verifikasi, serta dukungan parameter operasi dan pemeliharaan proses native (tidak menghosting file statis).

Saat layanan dimulai, layanan memanggil [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) untuk mendaftarkan hook deteksi, sehingga dapat menjalankan logika deteksi failover PostgreSQL dan Valkey yang konsisten dengan [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf) di lingkungan native.

Untuk penyelarasan frontend (misalnya `Captcha.hix`), jalankan `bun dev` di `~/rs/any/webc` dan gunakan bersama layanan backend lokal ini yang secara default mendengarkan di port `18762`.

## Item konfigurasi

Kontrol alamat pendengaran dan target koneksi backend melalui variabel lingkungan:

- `HOST` dan `PORT`: host dan port untuk mendengarkan, defaultnya `127.0.0.1` dan `18762`

- `PG_URL` dan `VK_URL`: string koneksi PostgreSQL / Valkey opsional, mendukung beberapa alamat node setara yang dipisahkan koma

- `REUSE_PORT` dan `PIN_CPU`: sakelar penggunaan ulang port serta nomor inti CPU untuk binding

- `CTRL_UDS` dan `READY_FILE`: path soket kontrol serta file pemberitahuan port siap, digunakan skrip pengujian untuk menunggu layanan dimulai secara sinkron

## Build dan pengujian

```sh
# Kompilasi dan mulai backend native (secara default mendengarkan di http://127.0.0.1:18762)
moon run --target native demo/native

# Jalankan pengujian end-to-end yang mencakup demo/native dan demo/cf
bun test ./demo/test.js
```
