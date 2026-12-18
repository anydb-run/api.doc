# hix/bench

Комплекс мікробенчмарків та тестів продуктивності end-to-end-планування для RPC-фреймворку `hix`, що охоплює кодування/декодування провідникового протоколу, кодування Cookie та розподіл одночасних запитів на сервері, із порівнянням із нативною референсною реалізацією `hix` на Rust.

Основні компоненти див. у [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) та [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Спосіб запуску

Запустити релізні бенчмарки в режимі Native або Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Запустити повний набір бенчмарків для Native, Wasm-GC і контрольної групи на Rust та вивести зведені результати:

```bash
bun ./hix/bench/script/run.js
```

## Тестові показники

- `frame_encode_16` / `frame_encode_into_16`: незалежне кодування пакетів відповідей у пакетному режимі та кодування з повторним використанням буфера
- `frame_decode_16` / `frame_decode_view_16`: повне декодування пакетів відповідей у пакетному режимі та обхід переглядів без копіювання даних
- `call_li_roundtrip_8`: двосторонній обмін із кодуванням/декодуванням `icode` пакетних запитів `CallLi` та перевіркою параметрів
- `b64url_roundtrip_64`: пропускна здатність кодування/декодування base64url для пристроєвих Cookie
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: end-to-end-планування одиночного унарного виклику, одночасних пакетних викликів та потокової передачі на сервері
- `cookie_i_existing`: час повного RPC-ланцюга з підключеним мідлвером `CookieI` та дійсним пристроєвим Cookie
