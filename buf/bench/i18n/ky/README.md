# buf/bench

Жогорку өндүрүмдүү байттык буферлер жана нөл көчүрүү менен сканерлөө эталондук тест топтому, [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` жана `ReadBuf`) стандарттык китепканадагы `@buffer.Buffer`, `BytesView` жана скалярдык талдоо ишке ашыруулары менен салыштырылат.

## Иштетүү ыкмасы

Native же Wasm-GC шартында release режиминдеги эталондук тестти иштетүү:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Эталондук тест скрипти аркылуу иштетип, салыштыруучу диаграмманы же эң көп убакыт сарпталган жерлердин талдоосун чыгаруу:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Баалоо көрсөткүчтөрү

- `push_u32_le_4k` / `push_u64_le_4k`: кичи эндирээктик тартиптеги 32 биттик жана 64 биттик белгисиз бүтүн сандарды топтом түрүндө жазуу
- `push_bytes_64k` / `push_utf8_4k`: байттардын чоң үзүндүсүн кошумчалоо жана ASCII/UTF-8 саптарын коддоп жазуу
- `frame_mux_4k`: узундугун кийин толтуруу (`patch_uint32_le`) менен бир нече кадрдан турган бинардык пакеттерди мультиплекстеп жазуу
- `find_byte_4k` / `find_crlf_4k`: `ReadBuf` аркылуу бир байт (`\n`) жана сап алмашуу белгиси (`\r\n`) менен жогорку ылдамдыкта издөө
- `parse_i64_64x18`: `ReadBuf::parse_ascii_int64` аркылуу ASCII ондук бүтүн сандарын топтом түрүндө талдоо
