# hix/bench

Microbenchmark- en end-to-end scheduling-prestatietestkit voor het `hix` RPC-framework, met wireprotocol-encodering/-decodering, cookie-encodering en distributie van gelijktijdige serveraanvragen, vergeleken met de native Rust `hix`-referentieimplementatie.

Zie voor de kerncomponenten [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) en [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Uitvoeringswijze

Voer de release-benchmarks uit onder Native of Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Voer de volledige benchmarkset uit voor Native, Wasm-GC en de Rust-controlegroep en genereer een samenvatting:

```bash
bun ./hix/bench/script/run.js
```

## Beoordeelde onderwerpen

- `frame_encode_16` / `frame_encode_into_16`: onafhankelijke codering van responsframes in batches en codering met bufferhergebruik
- `frame_decode_16` / `frame_decode_view_16`: volledige decodering van responsframes in batches en zero-copy-weergave-iteratie
- `call_li_roundtrip_8`: `CallLi`-batchaanvragen met `icode`-encodering/-decodering en roundtrip-parametercontrole
- `b64url_roundtrip_64`: doorvoer van base64url-encodering/-decodering voor apparaatcookies
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: end-to-end scheduling van een enkele unary-aanroep, gelijktijdige batchaanroepen en gestreamde serverpushes
- `cookie_i_existing`: totale doorlooptijd van een volledige RPC-verbinding met gemounte `CookieI`-middleware en een geldige apparaatcookie
