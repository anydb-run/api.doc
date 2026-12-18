# http/bench/tcp

Perbandingan tolok ukur throughput server TCP loopback HTTP/1.1, membandingkan kinerja server buatan sendiri [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) dengan server `moonbitlang/core/async/http` resmi di bawah pengujian tekanan konkuren loopback lokal yang sama.

Microlenchmark tingkat memori dapat dilihat di [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Cara Menjalankan

Tolok ukur ini hanya mendukung target Native, dapat dijalankan langsung atau melalui skrip agregasi untuk menampilkan perbandingan throughput:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Item Pengujian

- `tcp_get_c1_300`: Permintaan `GET /health` berkelanjutan melalui satu koneksi persisten
- `tcp_get_c16_1600`: Permintaan `GET /health` melalui beberapa koneksi persisten secara konkuren
- `tcp_put128_c16_1600`: Permintaan echo `PUT /echo` dengan payload 128 byte melalui beberapa koneksi persisten secara konkuren
