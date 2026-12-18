# hix/bench

`hix` RPC-rammeverk: testsett for mikrobenchmarking og end-to-end-planleggingsprestande, som dekker koding/avkoding av trådprotokollen, Cookie-koding og server-basert distribusjon av samtidige forespørsler, med sammenligning mot den native Rust `hix`-referanseimplementasjonen.

Hovedkomponentene finnes i [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) og [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Kjøringsmåte

Kjør release-benchmarken under Native eller Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Kjør hele benchmarksettet for Native, Wasm-GC og Rust-kontrollgruppen, og vis oppsummeringen:

```bash
bun ./hix/bench/script/run.js
```

## Evalueringspunkter

- `frame_encode_16` / `frame_encode_into_16`: Uavhengig koding av responsrammer i batch og koding med gjenbruk av buffer
- `frame_decode_16` / `frame_decode_view_16`: Full avkoding av responsrammer i batch og nullkopi-gjennomgang med visninger
- `call_li_roundtrip_8`: Koding/avkoding av `icode` for `CallLi`-batchforespørsler samt rundtur med parametervalidering
- `b64url_roundtrip_64`: Gjennomstrømning ved base64url-koding og -avkoding av enhets-Cookies
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: End-to-end-planlegging av enkelt anrop, samtidige batchanrop og strømmede pusher fra serveren
- `cookie_i_existing`: Full RPC-kjedetid når `CookieI`-middleware er montert og en gyldig enhets-Cookie sendes med
