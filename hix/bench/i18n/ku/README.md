# hix/bench

Kîtê benchmarkên mîkro û ceribandina performansa veavakirina dawiya-dawiya ji bo çarçoveya RPC ya `hix`, kodkirin û vekodina protokola xêzî, kodkirina Cookie û belavkirina daxwazên hevdem ên aliyê serverê dihewîne, û bi pêkanîna referansê ya xwemalî ya Rustê `hix` re tê berawirdkirin.

Pêkhateyên sereke li [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) û [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) ne.

## Awayê xebitandinê

Di bin Native an Wasm-GC de benchmarkên release bixebitînin:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Hemû benchmarkên komên Native, Wasm-GC û komê kontrola Rustê bixebitînin û berhevkirinê derxin:

```bash
bun ./hix/bench/script/run.js
```

## Projeyên nirxandinê

- `frame_encode_16` / `frame_encode_into_16`：kodkirina serbixwe ya çarçoveyên bersivê yên komî û kodkirina bi dubare bikaranîna bufferê
- `frame_decode_16` / `frame_decode_view_16`：vekodina temam a çarçoveyên bersivê yên komî û gerîna bi dîtinên sifir-kopiyê
- `call_li_roundtrip_8`：kodkirin û vekodina `icode` ya daxwazên komî yên `CallLi` û vegerandina kontrola parametreyan
- `b64url_roundtrip_64`：leza kodkirin û vekodina base64url a Cookie-a amûrê
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`：yek bangkirina yekane, bangkirinên komî yên hevdem û şandina herikbar a aliyê serverê bi veavakirina dawiya-dawiya
- `cookie_i_existing`：dema lînkayeke RPC ya temam bi navgîniya `CookieI` ya girêdayî û bi Cookie-a amûrê ya derbasbûyî
