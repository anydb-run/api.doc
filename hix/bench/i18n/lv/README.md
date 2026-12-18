# hix/bench

`hix` RPC ietvara mikrobāzliņu un gala-gala plānošanas veiktspējas testu komplekts, kas aptver vadu protokola kodēšanu un dekodēšanu, sīkdatņu kodēšanu un servera puses konkurento pieprasījumu izplatīšanu, kā arī salīdzinājumu ar Rusta natīvo `hix` paraugimplementāciju.

Galvenie komponenti ir [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) un [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Kā palaist

Palaist release bāzliņus Native vai Wasm-GC režīmā:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Palaist pilno bāzliņu komplektu Native, Wasm-GC un Rusta kontrolgrupā un izvest kopsavilkumu:

```bash
bun ./hix/bench/script/run.js
```

## Testējamie rādītāji

- `frame_encode_16` / `frame_encode_into_16`: atbildes kadru masveida neatkarīga kodēšana un bufera atkārtota izmantošana
- `frame_decode_16` / `frame_decode_view_16`: atbildes kadru masveida pilnīga dekodēšana un nullas kopēšanas skatījuma iterācija
- `call_li_roundtrip_8`: `CallLi` masveida pieprasījumu `icode` kodēšana un dekodēšana ar parametru validācijas atgriezenisko ceļu
- `b64url_roundtrip_64`: ierīces sīkdatnes base64url kodēšanas un dekodēšanas caurlaides spēja
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: vienkāršs vienas izsaukums, konkurenti masveida izsaukumi un servera puses straumes gala-gala plānošana
- `cookie_i_existing`: pilna RPC saites darbības laiks ar pievienotu `CookieI` starpslāni un derīgu ierīces sīkdatni
