# hix/bench

Mfumo wa microbenchmarks na seti ya majaribio ya utendaji wa upangaji mwanzo-hadi-mwisho kwa mfumo wa `hix` RPC, inayojumuisha uwekaji na utenganishaji wa protokoli ya waya, uwekaji wa Cookie na usambazaji wa maombi ya wakati-mwendo kwenye seva, pamoja na ulinganishaji na utekelezaji rejea wa asili wa Rust `hix`.

Vipengele vya msingi viko katika [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) na [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Jinsi ya Kuendesha

Endesha majaribio ya utendaji ya toleo la release chini ya Native au Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Endesha seti kamili ya majaribio ya Native, Wasm-GC na kundi la kulinganisha la Rust, kisha utoe muhtasari:

```bash
bun ./hix/bench/script/run.js
```

## Vipimo vya Utendaji

- `frame_encode_16` / `frame_encode_into_16`: uwekaji wa fremu za majibu kwa wingi kwa kujitegemea na uwekaji kwa kutumia tena buferi
- `frame_decode_16` / `frame_decode_view_16`: utenganishaji kamili wa fremu za majibu kwa wingi na kuzungusha kwa mtazamo usionakili nakala
- `call_li_roundtrip_8`: uwekaji na utenganishaji wa `icode` ya maombi ya `CallLi` kwa wingi pamoja na ukaguzi wa vigezo katika safari ya kwenda na kurudi
- `b64url_roundtrip_64`: kasi ya uwekaji na utenganishaji wa base64url ya Cookie ya kifaa
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: upangaji mwanzo-hadi-mwisho wa ombi moja la unary, maombi ya wingi ya wakati-mwendo na utoaji wa mtiririko kutoka kwenye seva
- `cookie_i_existing`: muda wa mnyororo kamili wa RPC ukiongeza middleware ya `CookieI` na kutumia Cookie halali ya kifaa
