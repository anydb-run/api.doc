# http/bench

HTTP protokolining asosiy komponentlari, vositalar konveyeri va HTTP/1.1 konveyerlashgan xizmatlar uchun mikrobendirnoma to'plami; so'rov sarlavhalarini tahlil qilish, yo'nalish taqsimlash va xotira konveyeri ulanishlarini qayta ishlash sarf vaqtini o'lchaydi.

[http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) va [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) paketlarini qamrab oladi; haqiqiy halqa (loopback) TCP taqqoslash uchun [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) ga qarang.

## Ishga tushirish usuli

Xotira darajasidagi HTTP mikrobendirnomalarini Native yoki Wasm-GC rejimida ishga tushiring:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Native, Wasm-GC mikrobendirnomalari va halqa (loopback) TCP taqqoslash sinovini bir bosishda ishga tushiring:

```bash
bun ./http/bench/script/run.js
```

## Baholash ko'rsatkichlari

- `headers_get_set_64`: `Headers` obyektlarida katta-kiçük harflarga sezgirlisiz qidiruv, qo'yish va o'chirish amallari
- `cookie_get_multi_64`: `@base.cookie_get` ko'p kalit-qiymatli `Cookie` so'rov sarlavhasidan belgilangan maydonni ajratib oladi
- `router_mw_put_16`: `Router` orqali `Cors`, `RealIp` va `TraceLog` vositalar stog'idan o'tgan `PUT` so'rovining yo'nalish taqsimlashi
- `h1_pipe_get_20` / `h1_pipe_put_10`: `@h1.serve_conn` tomonidan xotira konveyerida HTTP/1.1 konveyerlashgan `GET` va `PUT` so'rovlarni qayta ishlash
