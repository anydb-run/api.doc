# hix/bench

Микробенчмарк-комплет за перформанси на распоредување крај-до-крај за RPC-рамката `hix`, кој опфаќа кодирање/декодирање на жичаниот протокол, кодирање на Cookie и распределба на истовремени барања на серверот, со споредба со референтната Rust-нативна `hix` имплементација.

Главните компоненти се наоѓаат во [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) и [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Начин на извршување

Извршување на release-бенчмаркот во Native или Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Извршување на целиот комплет бенчмаркови во Native, Wasm-GC и Rust контролна група и исписување на своден извештај:

```bash
bun ./hix/bench/script/run.js
```

## Предмети на оценување

- `frame_encode_16` / `frame_encode_into_16`: независно кодирање на пакетни рамки за одговор и кодирање со повторна употреба на бафер
- `frame_decode_16` / `frame_decode_view_16`: целосно декодирање на пакетни рамки за одговор и прегледување преку поглед без копирање
- `call_li_roundtrip_8`: двонасочно кодирање/декодирање на `icode` за пакетни барања `CallLi` и проверка на параметри
- `b64url_roundtrip_64`: проток при кодирање и декодирање на base64url за Cookie на уредот
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: крај-до-крај распоредување на единечен унарен повик, истовремени пакетни повици и стримско испраќање од серверот
- `cookie_i_existing`: вкупно време за целосна RPC-врска со монтиран посредник `CookieI` и валиден Cookie на уредот
