# hix/bench

Маҷмӯи санҷишҳои микро-бенчмарки фреймворки RPC ва иҷрои энд-то-энд барои `hix`, ки декодировка/кодировкаи протоколи хаттӣ, кодировкаи Cookie ва тақсимоти дархостҳои ҳамзамони сервериро фаро мегирад ва бо иҷрои намунавии аслии Rust-и `hix` муқоиса мешавад.

Компонентҳои асосӣ дар [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) ва [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) ҷойгиранд.

## Тарзи иҷро

Иҷрои бенчмарки release дар муҳити Native ё Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Иҷрои маҷмӯи пурраи бенчмаркҳо барои Native, Wasm-GC ва гурӯҳи муқоисавии Rust бо баровардани ҷамъбасти натиҷаҳо:

```bash
bun ./hix/bench/script/run.js
```

## Бандҳои арзёбӣ

- `frame_encode_16` / `frame_encode_into_16`: кодировкаи мустақилона ва кодировка бо истифодаи такрории буфер барои фреймҳои ҷавоби дастаҷамъшуда
- `frame_decode_16` / `frame_decode_view_16`: декодировкаи пурра ва гузариш аз дидгоҳи нул-кӯпӣ барои фреймҳои ҷавоби дастаҷамъшуда
- `call_li_roundtrip_8`: декодировка/кодировкаи `icode` ва санҷиши параметрҳо дар роҳи рафтуомад барои дархостҳои дастаҷамъшудаи `CallLi`
- `b64url_roundtrip_64`: ҳаҷми коркарди декодировка/кодировкаи base64url-и Cookie-и дастгоҳ
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: иҷрои энд-то-энд барои даъвати якгонаи unary, даъватҳои дастаҷамъшудаи ҳамзамон ва пахши ҷараёнии серверӣ
- `cookie_i_existing`: вақти сарфшуда барои пайванди пурраи RPC бо насби middleware-и `CookieI` ва дастрасии Cookie-и қонунии дастгоҳ
