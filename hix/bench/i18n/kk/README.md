# hix/bench

`hix` RPC фреймворкінің микро-бәсеке және ұштан-ұшқа кезекке қою өнімділігін сынақ жиынтығы; желілік протоколды кодтау-кодтан шығару, Cookie кодтау және сервердегі параллель сұрауларды тарату қамтылған, сондай-ақ Rust-тың нативті `hix` эталондық іске асырылымымен салыстырылады.

Негізгі компоненттерді [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) және [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) бөлімдерінен көріңіз.

## Іске қосу тәсілі

Native немесе Wasm-GC ортасында release бәсеке сынақтарын іске қосу:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Native, Wasm-GC және Rust бақылау тобының толық бәсеке сынақтарын іске қосып, қорытындыны шығару:

```bash
bun ./hix/bench/script/run.js
```

## Бағалау баптары

- `frame_encode_16` / `frame_encode_into_16`: жауап кадрларын топтап дербес кодтау және буферді қайта пайдаланып кодтау
- `frame_decode_16` / `frame_decode_view_16`: жауап кадрларын топтап толық кодтан шығару және нөлдік көшіру арқылы көріністерді аралау
- `call_li_roundtrip_8`: `CallLi` топтап сұрауларының `icode` кодтау-кодтан шығаруы және параметрлерді тексеру арқылы тура-кері айналымы
- `b64url_roundtrip_64`: құрылғы Cookie-ін base64url арқылы кодтау-кодтан шығару өнімділігі
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: бір реттік unary шақыру, параллель топтап шақырулар және сервердің ағындық ілгерілетуін ұштан-ұшқа кезекке қою
- `cookie_i_existing`: `CookieI` ортаңғы модулін жалғап, жарамды құрылғы Cookie-ін алып жүретін толық RPC байланысының орындалу уақыты
