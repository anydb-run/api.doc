# hix/bench

Mikrobezmarková a end-to-end testovacia súprava výkonnosti plánovania RPC rámca `hix`, zahŕňajúca kódovanie a dekódovanie lineárneho protokolu, kódovanie Cookie a distribúciu súbežných požiadaviek na strane servera, porovnávaná s natívnou referenčnou implementáciou `hix` v Ruste.

Hlavné komponenty nájdete v [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) a [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Spôsob spustenia

Spustite release benchmark v prostredí Native alebo Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Spustite kompletnú sadu benchmarkov pre Native, Wasm-GC a Rustovú kontrolnú skupinu a zobrazte súhrn:

```bash
bun ./hix/bench/script/run.js
```

## Testované položky

- `frame_encode_16` / `frame_encode_into_16`: nezávislé kódovanie hromadných odozvových rámikov a kódovanie so znovupoužitím vyrovnávacej pamäte
- `frame_decode_16` / `frame_decode_view_16`: úplné dekódovanie hromadných odozvových rámikov a prechádzanie zobrazením bez kopírovania
- `call_li_roundtrip_8`: obojsmerné kódovanie a dekódovanie `icode` hromadných požiadaviek `CallLi` a overovanie parametrov
- `b64url_roundtrip_64`: priepustnosť kódovania a dekódovania base64url cookie zariadenia
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: end-to-end plánovanie jednorazovej unárnej výzvy, súbežných hromadných výziev a streamového odosielania na strane servera
- `cookie_i_existing`: čas potrebný na úplnú RPC linku so namontovaným middleware `CookieI` a platným cookie zariadenia
