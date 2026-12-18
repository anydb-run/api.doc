# http/bench

کۆمەڵەی بنەڕەتیی پێکهاتەکانی پرۆتۆکۆڵی HTTP، پایپلاینی میدڵوێر و کیتی مایکرۆبێنچمارکی خزمەتگوزاریی پایپلاینی HTTP/1.1، بۆ پێوانەکردنی کاتی پێویست بۆ شیکردنەوەی سەری داواکاری، دابەشکردنی ڕووت و پرۆسەکردنی پەیوەندیی پایپلاینی بیرگە.

پێکهاتووە لە [http/base](https://github.com/anydb-run/api/tree/main/http/base)، [http/srv](https://github.com/anydb-run/api/tree/main/http/srv)، [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) و [http/h1](https://github.com/anydb-run/api/tree/main/http/h1)؛ بۆ بەراوردکردنی ڕاستەقینەی TCPی ڕاگەڕاندنەوە، بڕوانە [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## شێوازی کارپێکردن

مایکرۆبێنچمارکی HTTPی ئاستی بیرگە لە ژێر Native یان Wasm-GCدا بەڕێوە ببە:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

بە یەک کلیک مایکرۆبێنچمارکی Native و Wasm-GC، هەروەها تاقیکردنەوەی بەراوردکاریی TCPی ڕاگەڕاندنەوە بەڕێوە ببە:

```bash
bun ./http/bench/script/run.js
```

## بابەتەکانی هەڵسەنگاندن

- `headers_get_set_64`：کرداری گەڕان، دانان و سڕینەوەی `Headers` کە جیاوازیی نێوان پیتی گەورە و بچووک لەبەرچاو ناگرێت
- `cookie_get_multi_64`：`@base.cookie_get` بۆ دەرهێنانی فیلدی دیاریکراو لە سەری داواکاریی `Cookie`ی چەند-کلیل-بەها
- `router_mw_put_16`：دابەشکردنی ڕووتی داواکاریی `PUT` لەلایەن `Router` دوای تێپەڕاندن لە ستاکی میدڵوێرەکانی `Cors`، `RealIp` و `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`：پرۆسەکردنی داواکاریی پایپلاینی HTTP/1.1ی `GET` و `PUT` لەلایەن `@h1.serve_conn` لەسەر پایپلاینی بیرگە
