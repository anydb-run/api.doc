# http/bench

HTTP پروتوكولىنىڭ ئاساسىي ئۈستۈرۈملىرى، ئوتتۇرا قاتلام لىنىيەسى ۋە HTTP/1.1 لىنىيەلەندۈرۈلگەن خىزمەت مىكرو-بېنچمارك تىنىملىقى، سوراغ باشلىرىنى تەھلىل قىلىش، يول تەقسىملىشىش ۋە يەددە ئارچا ئۇلىشىش مەشغۇلات ۋاقتىنى ئۆلچەيدۇ.

[http/base](https://github.com/anydb-run/api/tree/main/http/base)، [http/srv](https://github.com/anydb-run/api/tree/main/http/srv)، [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) ۋە [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) نى ئۆز ئىچىگە ئالىدۇ، ھەقىقىي ھالقاق TCP سېلىشتۇرمىسى ئۈچۈن [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) نى كۆرۈڭ.

## ئىجرا قىلىش ئۇسۇلى

Native ياكى Wasm-GC مودىدا يەددە HTTP مىكرو-بېنچماركىنى ئىجرا قىلىش:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

بىر كېسىشتە Native، Wasm-GC مىكرو-بېنچماركلىرى ۋە ھالقاق TCP سېلىشتۇرما سىناقلىرىنى ئىجرا قىلىش:

```bash
bun ./http/bench/script/run.js
```

## سىناق قىسىملىرى

- `headers_get_set_64`：`Headers` نىڭ ھەرىپ كۆلىكىگە سەزىمھار بولمىغان ئىزدەش، تەڭشەش ۋە ئۆچۈرۈش ئۆپېراتسىيەلىرى
- `cookie_get_multi_64`：`@base.cookie_get` ئارقىلىق كۆپ ۋىلاھ-قىممەت جۈپلىرىدىن تەركىب بولغان `Cookie` سوراۋ تېتۇرىدىن بېرىلگەن مەيدانلارنى چىقىرىۋېتىش
- `router_mw_put_16`：`Router` نىڭ `Cors`، `RealIp` ۋە `TraceLog` ئوتتۇراچى تىزىقى ئارقىلىق `PUT` رۇت يۆللىنىشى
- `h1_pipe_get_20` / `h1_pipe_put_10`：`@h1.serve_conn` ئارقىلىق ئىسپۇرداق بۇرۇدىقتىكى HTTP/1.1 خەۋەر يولىدىن ئۆتۈرۈلگەن `GET` ۋە `PUT` سوراۋلىرىنى بىر تەرەپ قىلىش
