# hix/bench

`hix` RPC-rama mikro-benchmarka kaj fino-fina disparta rendimenttestaro, kovranta liniprotokolan kodadon kaj malkodadon, Cookie-kodon kaj samtempan servilan petdispartadon, komparate kun la Rusta nacia `hix`-referenca realigo.

La kernaj komponantoj troviĝas en [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) kaj [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Funkciiga maniero

Funkciigu la release-benchmarkon sub Native aŭ Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Funkciigu la tutan benchmarkaron por Native, Wasm-GC kaj la Rusta kontrolgrupo, kaj eligu resumon:

```bash
bun ./hix/bench/script/run.js
```

## Taksindikoj

- `frame_encode_16` / `frame_encode_into_16`: sendependa kodado de amasaj respondaj kadroj kaj kodado per buferreuzo
- `frame_decode_16` / `frame_decode_view_16`: plena malkodado de amasaj respondaj kadroj kaj traversado per senkopieaj rigardoj
- `call_li_roundtrip_8`: `CallLi`-amasa peto — `icode`-kodado/malkodado kaj parametropa kontrolo en revenvoja ciklo
- `b64url_roundtrip_64`: base64url-koda/malkoda trapasokapablo de aparato-Cookies
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: fino-fina disparto de unuopa unuvala voko, samtempa amasa voko kaj servila flu-puŝado
- `cookie_i_existing`: daŭro de la plena RPC-ligo kun montita `CookieI`-mezprogramo kaj valida aparato-Cookie
