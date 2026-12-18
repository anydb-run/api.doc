# demo/db

Pustaka adaptasi deteksi basis data dan cache lintas target `native`, `wasm`, dan `wasm-gc`, yang digunakan untuk menghilangkan kode koneksi yang berulang antara layanan lokal baris perintah dan entri fungsi tepi.

Pustaka ini mendaftarkan implementasi pembuatan koneksi dan deteksi peer PostgreSQL serta Valkey ke [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), sehingga paket bisnis inti tetap bebas dari dependensi klien basis data.

## Penggunaan dan Antarmuka

Setelah diimpor ke dalam `moon.pkg` paket entri host, cukup daftarkan sekali pada tahap inisialisasi layanan:

```moonbit
// Daftarkan hook deteksi basis data dan cache saat inisialisasi layanan
@demo_db.register()

// Dapat juga langsung memasukkan string koneksi (mendukung alamat multi-peer yang dipisahkan koma) untuk melakukan deteksi
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Konvensi nilai kembalian antarmuka adalah sebagai berikut:

- Jika masukan kosong atau seluruhnya berisi item spasi kosong, akan mengembalikan `"skipped"`

- Masing-masing peer dianalisis secara berurutan, lalu memanggil `@pg.PeerClient::connect` (mengeksekusi `SELECT version()`) atau `@vk.PeerClient::connect` (mengeksekusi `@vk.ping`); jika node pertama tidak dapat dijangkau, secara otomatis akan beralih ke node berikutnya

- Jika deteksi berhasil, akan mengembalikan `"ok: <teks yang dikembalikan server>"`; jika gagal, akan mengembalikan `"err: <pesan kesalahan>"`

Parameter koneksi lainnya (seperti TLS, batas waktu, dan otentikasi) menggunakan kembali parser URI dari [pg](https://atomgit.com/anydb/api/tree/main/pg) dan [vk](https://atomgit.com/anydb/api/tree/main/vk).
