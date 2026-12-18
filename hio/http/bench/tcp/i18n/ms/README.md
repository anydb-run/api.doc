# http/bench/tcp

Penanda aras perbandingan daya pemprosesan pelayan TCP gelung balik HTTP/1.1, membandingkan prestasi pelayan [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) buatan sendiri dengan `moonbitlang/core/async/http` rasmi di bawah ujian tekanan serentak gelung balik tempatan yang sama.

Lihat [http/bench](https://github.com/anydb-run/api/tree/main/http/bench) untuk penanda aras mikro peringkat memori.

## Cara menjalankan

Penanda aras ini hanya menyokong sasaran Native, boleh dijalankan terus atau melalui skrip ringkasan untuk mengeluarkan perbandingan daya pemprosesan:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Projek penilaian

- `tcp_get_c1_300`: Permintaan berterusan `GET /health` melalui satu sambungan kekal
- `tcp_get_c16_1600`: Permintaan `GET /health` melalui pelbagai sambungan kekal secara serentak
- `tcp_put128_c16_1600`: Permintaan gema `PUT /echo` dengan muatan 128 bait melalui pelbagai sambungan kekal secara serentak
