# hix/bench

`hix` RPC-kerfisviðmiðun og heildarflutningsprófanir fyrir skedskil og streymi, þar á meðal kóðun og afkóðun línuviðmóts, Cookie-kóðun og samhliða viðförun á þjóni, samanburður við upprunalega `hix`-útfærsluna í Rust.

Helstu íhlutirnar eru í [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) og [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Hvernig á að keyra

Keyrðu release-viðmiðunina í Native eða Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Keyrðu allar viðmiðanirnar fyrir Native, Wasm-GC og Rust-bekkjarhópinn og sýndu samantekt:

```bash
bun ./hix/bench/script/run.js
```

## Prófanir

- `frame_encode_16` / `frame_encode_into_16`: sjálfstæð kóðun svara-ramma í hópum og kóðun með endurnýjun buffertækis
- `frame_decode_16` / `frame_decode_view_16`: full afkóðun svara-ramma í hópum og yfirferð með núllafritunarsýnum
- `call_li_roundtrip_8`: `CallLi`-fyrirspurnir í hópum, `icode`-kóðun og afkóðun ásamt gildisvörun viðförunar
- `b64url_roundtrip_64`: gegnumtími base64url-kóðunar og afkóðunar fyrir Cookie tækisins
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: heildarflutningstími fyrir eina einingakall, samhliða hópaköll og streymingar frá þjóni
- `cookie_i_existing`: heildartími RPC-tengils þegar `CookieI`-millivera er tengd og lögmætt Cookie tækisins er sent með
