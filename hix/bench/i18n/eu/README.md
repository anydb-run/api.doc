# hix/bench

`hix` RPC markoaren mikro-erreferentzia eta muturretik muturrerako programazioaren errendimendu-proba-sorta; protokolo linealaren kodetzea eta dekodetzea, Cookieen kodetzea eta zerbitzariaren eskaera konkurrenteen banaketa barne hartzen ditu, Rusteko jatorrizko `hix` erreferentzia-inplementazioarekin alderatuta.

Osagai nagusiak [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) eta [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) ikus daitezke.

## Exekuzio-modua

Exekutatu kaleratze-benchmarkak Native edo Wasm-GC pean:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Exekutatu Native, Wasm-GC eta Rusteko kontrol-taldearen benchmark multzo osoa eta atera laburpena:

```bash
bun ./hix/bench/script/run.js
```

## Ebaluazio-eremuak

- `frame_encode_16` / `frame_encode_into_16`: erantzun-multzoko frameen kodetze independentea eta bufer-berrerabilera bidezko kodetzea
- `frame_decode_16` / `frame_decode_view_16`: erantzun-multzoko frameen dekodetze osoa eta zero-kopiako ikuspegen iragaitzea
- `call_li_roundtrip_8`: `CallLi` eskaera-multzoen `icode` kodetzea eta dekodetzea, baita parametroen egiaztapeneko joan-etorria ere
- `b64url_roundtrip_64`: gailu-Cookiearen base64url kodetzearen eta dekodetzearen zama-eraginkortasuna
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: deialdi unario bakarra, deialdi konkurrente multzoak eta zerbitzariaren fluxu-bidezko bidalketaren muturretik muturrerako programazioa
- `cookie_i_existing`: `CookieI` bitartekaria muntatuta eta gailu-Cookie baliozkoa eramanda egindako RPC kate osoaren gaindenbora
