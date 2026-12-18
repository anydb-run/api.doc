# http/bench

Suite penanda aras mikro untuk komponen asas protokol HTTP, saluran paip middleware dan perkhidmatan pipelining HTTP/1.1, yang mengukur masa yang diambil untuk penghuraian pengepala permintaan, penghantaran laluan dan pengendalian sambungan paip dalam memori.

Mencakupi [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) dan [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); perbandingan TCP gelung balik sebenar boleh dilihat di [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Cara menjalankan

Jalankan penanda aras mikro HTTP peringkat memori dalam Native atau Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Jalankan penanda aras mikro Native dan Wasm-GC serta ujian perbandingan TCP gelung balik dengan satu klik:

```bash
bun ./http/bench/script/run.js
```

## Item penilaian

- `headers_get_set_64`: Operasi carian, penetapan dan pemadaman `Headers` yang tidak peka huruf besar/kecil
- `cookie_get_multi_64`: `@base.cookie_get` mengekstrak medan yang ditentukan daripada pengepala permintaan `Cookie` yang mengandungi berbilang pasangan kunci-nilai
- `router_mw_put_16`: Penghantaran laluan `PUT` oleh `Router` melalui timbunan middleware `Cors`, `RealIp` dan `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`: Pemprosesan permintaan `GET` dan `PUT` pipelining HTTP/1.1 oleh `@h1.serve_conn` pada paip dalam memori
