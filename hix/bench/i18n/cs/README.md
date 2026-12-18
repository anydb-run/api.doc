# hix/bench

`hix` – mikrobenchmarkový a end-to-end testovací soubor pro výkon plánování RPC frameworku, zahrnující kódování/dekódování linkového protokolu, kódování Cookie a distribuci souběžných požadavků na serveru; porovnává se s nativní referenční implementací `hix` v Rustu.

Hlavní komponenty najdete v [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) a [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Spuštění

Spuštění release benchmarků v Native nebo Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Spuštění kompletní sady benchmarků pro Native, Wasm-GC a kontrolní skupinu Rust s výpisem souhrnu:

```bash
bun ./hix/bench/script/run.js
```

## Testované položky

- `frame_encode_16` / `frame_encode_into_16`: nezávislé kódování souboru odpovědí a kódování s opětovným použitím bufferu
- `frame_decode_16` / `frame_decode_view_16`: úplné dekódování souboru odpovědí a procházení zobrazení bez kopírování
- `call_li_roundtrip_8`: obousměrné kódování a dekódování `icode` pro hromadné požadavky `CallLi` a ověření parametrů
- `b64url_roundtrip_64`: propustnost kódování a dekódování base64url pro Cookie zařízení
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: end-to-end plánování jednorázové unární výzvy, souběžných hromadných výzev a streamového odesílání na serveru
- `cookie_i_existing`: celková doba trvání RPC linky s namontovaným middlewarem `CookieI` a platným Cookie zařízení
