# http/bench

HTTP протоколының нигез компонентлары, арадаш программа конвейерлары һәм HTTP/1.1 конвейерлау хезмәтләре микро-өлгеләү җыелмасы; сорау башлыкларын ачу, юнәлешләргә бүлү һәм хәтер конвейеры аша тоташуларны эшкәртү вакытын үлчи.

[http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) һәм [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) өлкәләрен үз эченә ала; чын эчке TCP чагыштыруы өчен [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) карагыз.

## Эшләтү ысулы

Native яки Wasm-GC шартларында хәтер дәрәҗәсендәге HTTP микро-өлгеләүләрен эшләтегез:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Native һәм Wasm-GC микро-өлгеләүләрен, шулай ук эчке TCP чагыштыру сынауын бер төймә белән эшләтегез:

```bash
bun ./http/bench/script/run.js
```

## Бәяләү проектлары

- `headers_get_set_64`: `Headers` объектларында баш хәрефкә карамыйча эзләү, кыйммәт билгеләү һәм бетерү операцияләре
- `cookie_get_multi_64`: `@base.cookie_get` ярдәмендә күп ачкыч-кыйммәтле `Cookie` сорау башлыгыннан билгеләнгән кырны чыгару
- `router_mw_put_16`: `Router` модуленең `Cors`, `RealIp` һәм `TraceLog` арадаш программа стегы аша `PUT` сорауларын юнәлешләргә бүлүе
- `h1_pipe_get_20` / `h1_pipe_put_10`: `@h1.serve_conn` тарафыннан хәтер конвейерында HTTP/1.1 конвейерлаулы `GET` һәм `PUT` сорауларын эшкәртү
