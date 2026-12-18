# hix/bench

`hix` RPC karkaso mikrotestavimo ir galas į galą tvarkymo našumo testavimo rinkinys, apimantis linijinio protokolo kodavimą ir dekodavimą, slapukų kodavimą bei serverio konkurencinių užklausų paskirstymą; palygintas su natyviu Rust `hix` etaloniniu įgyvendinimu。

Pagrindinius komponentus žr. [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) ir [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie)。

## Paleidimas

Paleiskite `release` testavimo rinkinį Native arba Wasm-GC aplinkoje：

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Paleiskite visą Native, Wasm-GC ir Rust kontrolinės grupės testavimo rinkinį ir išspausdinkite suvestinę：

```bash
bun ./hix/bench/script/run.js
```

## Vertinimo testai

- `frame_encode_16` / `frame_encode_into_16`：masinių atsakymo kadrų atskiras kodavimas ir buferio pakartotinio naudojimo kodavimas
- `frame_decode_16` / `frame_decode_view_16`：masinių atsakymo kadrų pilnas dekodavimas ir nulinio kopijavimo vaizdo apžiūra
- `call_li_roundtrip_8`：`CallLi` masinių užklausų `icode` kodavimas ir dekodavimas bei parametrų validacijos ciklas
- `b64url_roundtrip_64`：įrenginio slapuko base64url kodavimo ir dekodavimo našumas
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`：vienkartinis unarinis kvietimas, konkurencinis masinis kvietimas ir serverio srautinis pranešimas – galas į galą tvarkymas
- `cookie_i_existing`：pilos RPC grandinės trukmė prijungus `CookieI` tarpinę programą ir nusiunčiant teisėtą įrenginio slapuką
