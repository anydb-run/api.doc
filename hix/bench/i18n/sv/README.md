# hix/bench

`hix` RPC-ramverkets mikrobenchmark- och end-to-end-schemaläggningsprestandatestkit, som omfattar kodning/avkodning av linjeprotokoll, cookie-kodning och distribution av samtidiga anrop på serversidan, samt jämförelse med Rusts inbyggda referensimplementation `hix`.

Huvudkomponenterna finns i [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) och [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Körning

Kör release-benchmarken under Native eller Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Kör hela benchmarksviten för Native, Wasm-GC och Rust-kontrollgruppen och skriv ut en sammanfattning:

```bash
bun ./hix/bench/script/run.js
```

## Utvärderingsmoment

- `frame_encode_16` / `frame_encode_into_16`: kodning av batchvisa svarsramar, dels separat kodning, dels kodning med återanvänd buffert
- `frame_decode_16` / `frame_decode_view_16`: fullständig avkodning av batchvisa svarsramar samt nollkopierad vyiteration
- `call_li_roundtrip_8`: kodning/avkodning av `icode` för `CallLi`-batchanrop samt rundturst med parametervalidering
- `b64url_roundtrip_64`: genomströmning för base64url-kodning/avkodning av enhetscookies
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: end-to-end-schemaläggning för enskilda unära anrop, samtidiga batchanrop och strömmande push från servern
- `cookie_i_existing`: total tid för hela RPC-kedjan med monterad `CookieI`-middleware och giltig enhetscookie
