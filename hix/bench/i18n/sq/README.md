# hix/bench

Suita e testeve të mikro-benchmark-ut dhe e performancës së skedimit end-to-end për framework-un `hix` RPC, që mbulon kodimin/dekodimin e protokollit të linjës, kodimin e Cookie-ve dhe shpërndarjen konkurrente të kërkesave nga serveri, në krahasim me implementimin referues nativ të `hix` në Rust.

Për komponentët kryesorë, shihni [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) dhe [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Mënyra e ekzekutimit

Ekzekutoni benchmark-in e release-ut në Native ose Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Ekzekutoni të gjitha benchmark-et për grupet Native, Wasm-GC dhe Rust, pastaj nxirrni përmbledhjen:

```bash
bun ./hix/bench/script/run.js
```

## Projektet e vlerësimit

- `frame_encode_16` / `frame_encode_into_16`: kodimi i pavarur i kuadrove të përgjigjeve në grupe dhe kodimi me ripërdorim të buffer-it
- `frame_decode_16` / `frame_decode_view_16`: dekodimi i plotë i kuadrove të përgjigjeve në grupe dhe shfletimi me pamje zero-copy
- `call_li_roundtrip_8`: kodimi/dekodimi i `icode`-së së kërkesave në grupe me `CallLi` dhe verifikimi i parametrave në rrugën e ardhjes dhe të kthimit
- `b64url_roundtrip_64`: prodhueshmëria e kodimit/dekodimit base64url të Cookie-ve të pajisjes
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: skedimi end-to-end i një thirrjeje të vetme unare, thirrjeve në grupe konkurrente dhe shtysave me rrjedhë nga serveri
- `cookie_i_existing`: koha e përdorimit për një lidhje të plotë RPC me middleware-n `CookieI` të montuar dhe me një Cookie të ligjshme të pajisjes
