# hix/bench

Seata deuchainn micro-benchmark is rèiteachaidh bho cheann gu ceann airson crèatadair RPC `hix`, a' còmhdach còdachadh is de-chòdachadh protacail loidhne, còdachadh Cookie agus sgaoileadh iarrtasan co-shìnte an t-solaraiche, le coimeas ris an dearbh-riochdachadh tùsail `hix` ann an Rust.

Faicear na prìomh cho-phàirtean ann an [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) agus [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Dòigh obrachaidh

Ruit benchmark release fo Native no Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Ruit an seata iomlan de benchmarkan airson Native, Wasm-GC agus a' bhuidheann-smachd Rust, agus cuir a-mach geàrr-chunntas:

```bash
bun ./hix/bench/script/run.js
```

## Mheasaidhean

- `frame_encode_16` / `frame_encode_into_16`：còdachadh fa leth fhrèaman freagairt buidhne agus còdachadh le ath-chleachdadh bufer
- `frame_decode_16` / `frame_decode_view_16`：làn-dhe-chòdachadh fhrèaman freagairt buidhne agus siubhal tro sheallaidhean gun chòipeadh
- `call_li_roundtrip_8`：de-chòdachadh is còdachadh `icode` airson iarrtasan buidhne `CallLi` agus turas-air-ais dearbhaidh paramadairean
- `b64url_roundtrip_64`：tomhas troimhe còdachaidh is de-chòdachaidh base64url airson Cookie inneil
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`：gairm aon-riochd aon-ùine, gairmean buidhne co-shìnte agus puist sruthaiche an t-solaraiche – rèiteachadh bho cheann gu ceann
- `cookie_i_existing`：ùine iomlan slighe RPC le `CookieI` middleware air a chur an gnìomh agus Cookie inneil dligheach ga ghiùlan
