# http/bench

Камплект мікрабенчмаркаў базавых кампанентаў пратаколу HTTP, канвея сярэднікаў і пайплайнавага сервісу HTTP/1.1, які вымярае час разбору загалоўкаў запытаў, дыспачынгінгу маршрутаў і апрацоўкі злучэнняў у памятавым канале.

Ахоплівае [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) і [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); сапраўднае loopback TCP-параўнанне — у [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Спосаб запуску

Запуск памятных HTTP-мікрабенчмаркаў у рэжыме Native або Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Адзін запуск: мікрабенчмаркі Native і Wasm-GC разам з сапраўднымі loopback TCP-параўнальнымі тэстамі:

```bash
bun ./http/bench/script/run.js
```

## Пункты вымярэння

- `headers_get_set_64`: незалежныя ад рэгістру аперацыі пошуку, усталявання і выдалення для `Headers`
- `cookie_get_multi_64`: `@base.cookie_get` — вылучэнне пазначаных паляў з запытнага загалоўка `Cookie`, які змяшчае некалькі пар ключ-значэнне
- `router_mw_put_16`: дыспачынгінг `PUT`-маршрутаў праз `Router` з канвеям сярэднікаў `Cors`, `RealIp` і `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`: `@h1.serve_conn` — апрацоўка пайплайнавых запытаў `GET` і `PUT` па HTTP/1.1 на памятным канале
