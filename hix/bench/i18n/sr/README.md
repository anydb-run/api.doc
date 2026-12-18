# hix/bench

Микробенчмарк и комплет тестова за перформансе енд-то-енд распоређивања `hix` RPC оквира, који обухвата кодирање и декодирање жичаног протокола, кодирање колачића и расподелу истовремених захтева на серверу, уз поређење са изворном Rust `hix` референтном реализацијом.

Основне компоненте погледајте у [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) и [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Начин покретања

Покрените release бенчмарк у Native или Wasm-GC окружењу:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Покрените комплет бенчмаркова за Native, Wasm-GC и Rust контролну групу и прикажите сажетак:

```bash
bun ./hix/bench/script/run.js
```

## Предмети оцењивања

- `frame_encode_16` / `frame_encode_into_16`: независно кодирање пакета одговорних фремова и кодирање уз поновну употребу бафера
- `frame_decode_16` / `frame_decode_view_16`: потпуно декодирање пакета одговорних фремова и прелазак преко zero-copy приказа
- `call_li_roundtrip_8`: одлазак-повратак кодирања/декодирања `icode` и провера параметара за пакетне `CallLi` захтеве
- `b64url_roundtrip_64`: пропусни опсег base64url кодирања/декодирања колачића уређаја
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: енд-то-енд распоређивање једнократног унарног позива, истовремених пакетних позива и серверског стриминг слања
- `cookie_i_existing`: укупно време комплетног RPC ланца са монтираним `CookieI` middleware и важећим колачићем уређаја
