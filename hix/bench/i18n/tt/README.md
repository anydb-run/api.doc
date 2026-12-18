# hix/bench

`hix` RPC фреймворкы микро-бенчмарклары һәм очтан-очка диспетчеризация җитезлеген сынау җыелмасы; линия протоколын кодлау-кодтан чыгаруны, Cookie кодлауын һәм сервердагы параллель сорауларны бүлүне үз эченә ала, шулай ук Rust-ның туган `hix` референс-имплементациясе белән чагыштырыла.

Төп компонентларны [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) һәм [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) катлауларында табарсыз.

## Эшләтү ысулы

Native яки Wasm-GC шартларында release-бенчмаркны эшләтегез:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Native, Wasm-GC һәм Rust контрол төркеме өчен тулы бенчмарк җыелмасын эшләтеп, гомуми нәтиҗәне чыгарыгыз:

```bash
bun ./hix/bench/script/run.js
```

## Бәяләү проектлары

- `frame_encode_16` / `frame_encode_into_16`: җавап кадрларын күпләп аерым кодлау һәм буферны кабат кулланып кодлау
- `frame_decode_16` / `frame_decode_view_16`: җавап кадрларын күпләп тулысынча кодтан чыгару һәм нуль-күчерүле күренешләр буенча йөрү
- `call_li_roundtrip_8`: `CallLi` күпләп сораулары өчен `icode` кодлау-кодтан чыгару һәм параметрларны тикшерү буенча барып-кайту сынавы
- `b64url_roundtrip_64`: җайланма Cookie-сы өчен base64url кодлау-кодтан чыгару үткәрүчәнлеге
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: бер тапкырлы берәрле чакыру, параллель күпләп чакырулар һәм сервердан агымлы этәрүләрне очтан-очка диспетчеризация
- `cookie_i_existing`: `CookieI` middleware-ын тоташтырып, законлы җайланма Cookie-сы белән тулы RPC сызыгы узу вакыты
