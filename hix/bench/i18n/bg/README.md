# hix/bench

Набор от микробенчмарки и тестове за производителност на планирането от край до край за RPC рамката `hix`, обхващащ кодиране и декодиране на протокола по линията, кодиране на бисквитки и разпределяне на едновременни заявки от сървъра, в сравнение с нативната референтна реализация на `hix` в Rust.

Основните компоненти са в [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) и [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Начин на изпълнение

Изпълнение на release бенчмарка в Native или Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Изпълнение на пълния набор бенчмарки за Native, Wasm-GC и контролната група в Rust с извеждане на обобщение:

```bash
bun ./hix/bench/script/run.js
```

## Измервани показатели

- `frame_encode_16` / `frame_encode_into_16`: независимо кодиране на пакет от кадри на отговор и кодиране с повторно използване на буфер
- `frame_decode_16` / `frame_decode_view_16`: пълно декодиране на пакет от кадри на отговор и обхождане на изгледи без копиране
- `call_li_roundtrip_8`: двупосочно кодиране и декодиране на `icode` за пакетни заявки `CallLi` и проверка на параметрите
- `b64url_roundtrip_64`: пропускателна способност на кодирането и декодирането base64url на бисквитката на устройството
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: планиране от край до край при еднократно унарно повикване, едновременни пакетни повиквания и поточно предаване от сървъра
- `cookie_i_existing`: времето за цялата RPC верига с монтиран middleware `CookieI` и валидна бисквитка на устройството
