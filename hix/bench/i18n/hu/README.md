# hix/bench

A `hix` RPC keretrendszer mikrobenchmark- és végponttól végpontig terjedő ütemezési teljesítmény-tesztkészlete, amely magában foglalja a vonalprotokoll kódolását és dekódolását, a Cookie-kódolást, valamint a szerveroldali párhuzamos kérések elosztását, és összehasonlítja a Rust natív `hix` referenciaimplementációjával.

A fő komponensek: [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) és [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Futtatás

Release benchmark futtatása Native vagy Wasm-GC környezetben:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

A Native, Wasm-GC és Rust kontrollcsoport teljes benchmarkcsomagjának futtatása, valamint az összesített eredmények kiírása:

```bash
bun ./hix/bench/script/run.js
```

## Értékelt tesztek

- `frame_encode_16` / `frame_encode_into_16`: tömeges válaszkeretek külön-külön kódolása és puffert újrahasználó kódolása
- `frame_decode_16` / `frame_decode_view_16`: tömeges válaszkeretek teljes dekódolása és nullakopírozásos nézeteken keresztüli végigjárása
- `call_li_roundtrip_8`: a `CallLi` tömeges kérések `icode`-kódolása és -dekódolása, valamint a paraméter-ellenőrzés teljes körmenete
- `b64url_roundtrip_64`: az eszközcookie base64url-kódolásának és -dekódolásának áteresztőképessége
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: egyetlen egyszervű hívás, párhuzamos tömeges hívás és szerveroldali streames küldés végponttól végpontig terjedő ütemezése
- `cookie_i_existing`: a `CookieI` middleware csatolásával és érvényes eszközcookie-val végrehajtott teljes RPC-láncidő
