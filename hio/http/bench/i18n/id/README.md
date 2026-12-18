# http/bench

Suite mikro-benchmark untuk komponen dasar protokol HTTP, alur middleware, dan layanan pipelining HTTP/1.1, yang mengukur waktu parsing header permintaan, distribusi rute, dan pemrosesan koneksi pipa memori.

Mencakup [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw), dan [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); perbandingan TCP loopback yang sesungguhnya dapat dilihat di [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Cara Menjalankan

Jalankan mikro-benchmark HTTP tingkat memori di bawah Native atau Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Jalankan mikro-benchmark Native, Wasm-GC, dan tes perbandingan TCP loopback dalam satu perintah:

```bash
bun ./http/bench/script/run.js
```

## Item Evaluasi

- `headers_get_set_64`: Operasi pencarian, penetapan, dan penghapusan `Headers` yang tidak peka terhadap huruf besar-kecil
- `cookie_get_multi_64`: `@base.cookie_get` mengekstrak field tertentu dari header permintaan `Cookie` yang berisi banyak pasangan kunci-nilai
- `router_mw_put_16`: Distribusi rute `PUT` oleh `Router` melalui tumpukan middleware `Cors`, `RealIp`, dan `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`: Pemrosesan permintaan HTTP/1.1 pipelining `GET` dan `PUT` oleh `@h1.serve_conn` pada pipa memori
