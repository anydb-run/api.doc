# http/bench

Az HTTP-protokoll alapvető komponenseit, a middleware-ösvényt és az HTTP/1.1-es pipeline-alapú szolgáltatást vizsgáló mikrobenchmark-csomag; a kérelmi fejlécek elemzésének, az útválasztásnak és a memóriacsatornás kapcsolatok kezelésének időigényét méri.

Magában foglalja a [http/base](https://github.com/anydb-run/api/tree/main/http/base), a [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), a [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) és a [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) modulokat; a valós loopback TCP-ös összehasonlításhoz lásd a [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) részt.

## Használat

Memóriaszintű HTTP-mikrobenchmarkok futtatása Native vagy Wasm-GC környezetben:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Native, Wasm-GC mikrobenchmarkok és loopback TCP-ös összehasonlító teszt egy kattintással:

```bash
bun ./http/bench/script/run.js
```

## Vizsgált műveletek

- `headers_get_set_64`: a `Headers` nagy- és kisbetűket nem megkülönböztető lekérdezése, beállítása és törlése
- `cookie_get_multi_64`: a `@base.cookie_get` által a több kulcs-érték párt tartalmazó `Cookie`-kérelmi fejlécből meghatározott mezők kinyerése
- `router_mw_put_16`: a `Router` által végzett `PUT`-kérelmek útválasztása a `Cors`, a `RealIp` és a `TraceLog` middleware-rétegen keresztül
- `h1_pipe_get_20` / `h1_pipe_put_10`: az `@h1.serve_conn` által memóriacsatornán végrehajtott HTTP/1.1-es pipeline-olt `GET`- és `PUT`-kérelmek kezelése
