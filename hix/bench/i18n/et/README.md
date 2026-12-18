# hix/bench

`hix` RPC-raamistiku mikrobenchmarking- ja otsast-otsani planeerimise jõudluse testkomplekt, mis hõlmab liiniprotokollide kodeerimist ja dekodeerimist, küpsiste kodeerimist ning serveri poolset paralleelset päringute jaotamist, ning võrdleb neid Rusti kohaliku `hix`-referentsimplementatsiooniga.

Põhikomponendid asuvad [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) ja [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Käivitamine

Käivitage release-benchmark Native’i või Wasm-GC all:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Käivitage Native’i, Wasm-GC ja Rusti kontrollrühma täielik benchmark ning väljastage kokkuvõte:

```bash
bun ./hix/bench/script/run.js
```

## Hinnatavad projektid

- `frame_encode_16` / `frame_encode_into_16`: vastusekaadrite hulgi kodeerimine eraldi ning puhvri taaskasutusega kodeerimine
- `frame_decode_16` / `frame_decode_view_16`: vastusekaadrite hulgi täielik dekodeerimine ja nullkopeerimisvaadete läbikäimine
- `call_li_roundtrip_8`: `CallLi` hulgi päringute `icode` kodeerimine ja dekodeerimine ning parameetrite kontrolli edasi-tagasi protsess
- `b64url_roundtrip_64`: seadme küpsise base64url-kodeerimise ja -dekodeerimise läbilaskevõime
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: üksik üheargumendiline kõne, paralleelne hulgi kõne ning serveri poolne voogedastuse otsast-otsani planeerimine
- `cookie_i_existing`: `CookieI` vahetarkvara kinnitamine ja seadme kehtiva küpsisega täieliku RPC-ahela kulu
