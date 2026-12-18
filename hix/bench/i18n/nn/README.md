# hix/bench

Mikrobenchmark og testpakke for ende-til-ende-schedulering av `hix` RPC-rammeverket, som omfattar koding og avkoding av linjeprotokoll, Cookie-koding og distribusjon av samtidige førespurnader på tenarsida, samanlikna med den opphavlege `hix`-referanseimplementasjonen i Rust.

Hovudkomponentane finn du i [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) og [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Korleis å køyre

Køyre release-benchmarken under Native eller Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Køyre heile benchmarksettet for Native, Wasm-GC og Rust-kontrollgruppa, og skriv ut ei samanlikning:

```bash
bun ./hix/bench/script/run.js
```

## Evalueringspunkt

- `frame_encode_16` / `frame_encode_into_16`: uavhengig koding av svarrammer i batch og koding med gjenbruk av bufferar
- `frame_decode_16` / `frame_decode_view_16`: fullstendig avkoding av svarrammer i batch og traversering med null-kopierande visingar
- `call_li_roundtrip_8`: koding og avkoding av `icode` for `CallLi`-batch-førespurnader og rundtur med validering av parametrar
- `b64url_roundtrip_64`: gjennomstrøyming ved base64url-koding og -avkoding av enheits-Cookie
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: ende-til-ende-schedulering av éin enkelt unary-kall, samtidige batch-kall og strøyming frå tenarsida
- `cookie_i_existing`: total køyretid for heile RPC-kjeda når `CookieI`-middlewareen er montert og ein gyldig enheits-Cookie blir send med
