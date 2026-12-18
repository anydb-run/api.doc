# hix/bench

Mikrobenchmark- og end-to-end-schedulingsperformance-testsuite for `hix`-RPC-rammeverket, der dækker wire-protokol kodning/afkodning, Cookie-kodning samt server-side distribution af samtidige anmodninger, og sammenligner med Rusts native `hix`-referenceimplementering.

Kernekomponenter findes i [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) og [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Sådan køres det

Kør release-benchmarken under Native eller Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Kør hele benchmark-suiten for Native, Wasm-GC og Rust-kontrolgruppen og udskriv en sammenfatning:

```bash
bun ./hix/bench/script/run.js
```

## Evaluerede emner

- `frame_encode_16` / `frame_encode_into_16`: uafhængig kodning af batch-responsrammer og kodning med genbrug af buffer
- `frame_decode_16` / `frame_decode_view_16`: fuld afkodning af batch-responsrammer og traversal via zero-copy-visninger
- `call_li_roundtrip_8`: `CallLi`-batchanmodningers `icode`-kodning/afkodning og parametervalidering roundtrip
- `b64url_roundtrip_64`: gennemløb for base64url-kodning/afkodning af enheds-Cookie
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: end-to-end-scheduling af enkelt unary-anrop, samtidige batch-anrop og server-side streaming-push
- `cookie_i_existing`: total tid for en komplet RPC-kæde med monteret `CookieI`-middleware og en gyldig enheds-Cookie
