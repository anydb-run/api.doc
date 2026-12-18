# hix/bench

`hix` – nabor testov za mikro-merila in usklajevanje od začetka do konca za okvir RPC, ki zajema kodiranje in dekodiranje žičnega protokola, kodiranje piškotkov ter distribucijo sočasnih zahtevkov na strežniku, z primerjavo z izvirno referenčno implementacijo `hix` v Rustu.

Glavne komponente so v [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) in [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Način izvajanja

Izvedite merilne teste v različici release v okolju Native ali Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Izvedite celoten nabor merilnih testov za okolja Native, Wasm-GC in kontrolno skupino v Rustu ter prikažite povzetek:

```bash
bun ./hix/bench/script/run.js
```

## Testirani projekti

- `frame_encode_16` / `frame_encode_into_16`: neodvisno kodiranje serij odzivnih okvirjev in kodiranje z ponovno uporabo predpomnilnika
- `frame_decode_16` / `frame_decode_view_16`: popolno dekodiranje serij odzivnih okvirjev in pregled pogleda brez kopiranja
- `call_li_roundtrip_8`: dvostranski prenos kodiranja in dekodiranja `icode` za serijske zahtevke `CallLi` ter preverjanje parametrov
- `b64url_roundtrip_64`: pretočnost kodiranja in dekodiranja piškotkov naprav v formatu base64url
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: usklajevanje od začetka do konca za enojni klic, sočasne serije klicev in pretočno pošiljanje s strežnika
- `cookie_i_existing`: celotna časovna poraba verige RPC z nameščenim vmesnim programom `CookieI` in veljavnim piškom naprave
