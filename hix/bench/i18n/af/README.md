# hix/bench

`hix` RPC-raamwerk se mikrobenchmark- en end-to-end-beplanningsprestasietoetspakket, wat draadprotokol-kodeer/ontkodeer, Cookie-kodering en die verspreiding van gelyktydige versoekings op die bediener dek, en met die oorspronklike Rust `hix`-verwysingsimplementasie vergelyk.

Die kernkomponente is te sien in [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) en [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Bedieningsmetode

Voer die release-benchmark onder Native of Wasm-GC uit:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Voer die volledige reeks benchmarks vir Native, Wasm-GC en die Rust-kontrogroep uit en lewer ’n opsomming:

```bash
bun ./hix/bench/script/run.js
```

## Beoordelingsitems

- `frame_encode_16` / `frame_encode_into_16`: onafhanklike kodering van verskeie responsrame en kodering met hergebruik van buffertoestelle
- `frame_decode_16` / `frame_decode_view_16`: volledige ontkodering van verskeie responsrame en deurloping van zero-copy-aansigte
- `call_li_roundtrip_8`: `CallLi`-batchversoek se `icode`-kodeer/ontkodeer en parameterverifikasie in ’n heen-en-weer-proses
- `b64url_roundtrip_64`: deurspoel van base64url-kodeer/ontkodeer vir toestel-Cookies
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: end-to-end-beplanning van ’n enkele unêre oproep, gelyktydige batch-oproepe en stroomafstootings deur die bediener
- `cookie_i_existing`: totale tydsduur van die volledige RPC-ketting wanneer die `CookieI`-middelware aangeheg is en ’n geldige toestel-Cookie saamgedra word
