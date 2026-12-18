# demo/native

Titik masuk backend HTTP asli bagi aplikasi contoh, menyediakan penghalaan antara muka RPC binari, titik akhir kod pengesahan, serta sokongan parameter operasi dan penyelenggaraan proses asli (tidak menghoskan fail statik).

Semasa permulaan, perkhidmatan ini memanggil [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) untuk mendaftar cangkuk pengesanan, lantas menjalankan logik pengesanan penukaran kegagalan PostgreSQL dan Valkey yang selaras dengan [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf) dalam persekitaran asli.

Untuk penyelarasan bersama bahagian hadapan (seperti `Captcha.hix`), jalankan `bun dev` dalam `~/rs/any/webc` dan gunakan bersama perkhidmatan backend ini yang mendengar pada port lalai `18762`.

## Item konfigurasi

Kawal alamat pendengaran dan sasaran sambungan backend melalui pemboleh ubah persekitaran:

- `HOST` dan `PORT`: hos dan port pendengaran, secara lalai `127.0.0.1` dan `18762`

- `PG_URL` dan `VK_URL`: rentetan sambungan PostgreSQL / Valkey pilihan, menyokong beberapa alamat nod setara yang dipisahkan oleh koma

- `REUSE_PORT` dan `PIN_CPU`: suis penggunaan semula port serta nombor teras CPU untuk pengikatan

- `CTRL_UDS` dan `READY_FILE`: laluan soket kawalan serta fail pemberitahuan port sedia, digunakan oleh skrip ujian untuk menunggu perkhidmatan selesai dimulakan secara serentak

## Pembinaan dan ujian

```sh
# Kompilasi dan mulakan backend asli (secara lalai mendengar pada http://127.0.0.1:18762)
moon run --target native demo/native

# Jalankan ujian hujung ke hujung yang meliputi demo/native dan demo/cf
bun test ./demo/test.js
```
