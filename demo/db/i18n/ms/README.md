# demo/db

Pustaka penyesuaian pengesanan pangkalan data dan cache merentasi sasaran `native`, `wasm`, dan `wasm-gc`, digunakan untuk menghapuskan kod sambungan berulang antara perkhidmatan tempatan baris perintah dan titik masuk fungsi pinggir.

Ia mendaftarkan pelaksanaan penubuhan sambungan dan pengesanan rakan setara bagi PostgreSQL dan Valkey ke [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), membolehkan pakej perniagaan teras kekal tanpa sebarang kebergantungan klien pangkalan data.

## Penggunaan dan Antara Muka

Selepas diimport dalam `moon.pkg` pakej titik masuk hos, cukup daftarkan sekali semasa peringkat permulaan perkhidmatan:

```moonbit
// Daftar cangkuk pengesanan pangkalan data dan cache semasa pemulaan perkhidmatan
@demo_db.register()

// Anda juga boleh terus memasukkan rentetan sambungan (menyokong alamat berbilang nod rakan setara yang dipisahkan oleh koma) untuk melaksanakan pengesanan
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Konvensyen nilai pulangan antara muka adalah seperti berikut:

- Apabila input kosong atau semua item adalah kosong, ia mengembalikan `"skipped"`.

- Ia menghurai semua nod rakan setara secara berurutan dan memanggil `@pg.PeerClient::connect` (melaksanakan `SELECT version()`) atau `@vk.PeerClient::connect` (melaksanakan `@vk.ping`); apabila nod pertama tidak dapat dicapai, ia secara automatik beralih ke nod seterusnya.

- Jika pengesanan berjaya, ia mengembalikan `"ok: <teks yang dipulangkan oleh pelayan>"`; jika gagal, ia mengembalikan `"err: <mesej ralat>"`.

Parameter sambungan tambahan (seperti TLS, masa tamat tempoh, dan pengesahan) menggunakan semula penghurai URI daripada [pg](https://atomgit.com/anydb/api/tree/main/pg) dan [vk](https://atomgit.com/anydb/api/tree/main/vk).
