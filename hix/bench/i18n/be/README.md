# hix/bench

Набор мікрабэнчмаркаў і канцавых тэстаў прадукцыйнасці планавання для RPC-фреймворку `hix`, які ахоплівае кадаванне і дэкадаванне пратаколу лініі, кадаванне Cookie і размеркаванне адначасовых запытаў на серверы, а таксама параўноўвае вынікі з эталоннай рэалізацыяй `hix` на Rust.

Асноўныя кампаненты: [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) і [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Спосаб запуску

Запуск рэлізных бэнчмаркаў у рэжымах Native або Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Запуск поўнага набору бэнчмаркаў для Native, Wasm-GC і кантрольнай групы на Rust з вывадам зводкі:

```bash
bun ./hix/bench/script/run.js
```

## Тэставыя задачы

- `frame_encode_16` / `frame_encode_into_16`: незалежнае кадаванне пакетаў кадраў адказаў і кадаванне з паўторным выкарыстаннем буфера
- `frame_decode_16` / `frame_decode_view_16`: поўнае дэкадаванне пакетаў кадраў адказаў і абход віджэтаў без капіравання
- `call_li_roundtrip_8`: двайны абмен данымі для кадавання і дэкадавання `icode` пакета запытаў `CallLi` з праверкай параметраў
- `b64url_roundtrip_64`: прапускная здольнасць кадавання і дэкадавання base64url для Cookie прылады
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: канцавое планаванне адзінкавага выкліку, адначасовых пакетных выклікаў і патокавай перадачы ад сервера
- `cookie_i_existing`: час поўнага RPC-ланцужка з падключаным мідлвэрам `CookieI` і сапраўдным Cookie прылады
