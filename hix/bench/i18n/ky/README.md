# hix/bench

`hix` RPC фреймворкунун микро-бенчмарк жана учтан-учка жөнөтүүнү тестирлөө топтомун камтыйт; ага линиялык протоколду коддоо-чечүү, Cookie коддоо жана сервердеги параллелдүү суроолорду бөлүштүрүү кирет, ошондой эле Rust'тун нативдүү `hix` шилтеме ишке ашырылышы менен салыштырылат.

Негизги компоненттерди [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) жана [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) каталогдорунан көрөсүз.

## Иштетүү ыкмасы

Native же Wasm-GC шартында release режиминдеги бенчмаркты иштетүү:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Native, Wasm-GC жана Rust контролдук тобунун толук бенчмарк топтомун иштетип, жыйынтыкты чыгаруу:

```bash
bun ./hix/bench/script/run.js
```

## Баалоо көрсөткүчтөрү

- `frame_encode_16` / `frame_encode_into_16`: жооп кадрларын топтомдук түрдө өз-өзүнчө коддоо жана буферди кайра колдонуу аркылуу коддоо
- `frame_decode_16` / `frame_decode_view_16`: жооп кадрларын толук көлөмдө чечүү жана нөл көчүрүүчү көрүнүштү аралап чыгуу
- `call_li_roundtrip_8`: `CallLi` топтомдук суроолорунун `icode` коддоо-чечүүсү жана параметрлерди текшерүүнүн барып-келүү процесси
- `b64url_roundtrip_64`: түзмөк Cookie'синин base64url коддоо-чечүү өткөрүмдүүлүгү
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: бир жолку unary чакыруу, параллелдүү топтомдук чакыруу жана серверден агымдык жөнөтүүнү учтан-учка бөлүштүрүү
- `cookie_i_existing`: `CookieI` орточо катмарын орнотуп, жарактуу түзмөк Cookie'син алып жүргөн RPC байланышынын толук аткаруу убактысы
