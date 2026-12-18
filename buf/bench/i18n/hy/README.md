# buf/bench

Բարձր արդյունավետությամբ բայթային բուֆերների և զրոյական պատճենմամբ սկանավորման հենանիշային հավաքածու, որը համեմատում է [buf](https://github.com/anydb-run/api/tree/main/buf)-ը (`ByteBuf` և `ReadBuf`) ստանդարտ գրադարանի `@buffer.Buffer`-ի, `BytesView`-ի և սկալյար վերլուծման իրականացումների հետ։

## Գործարկման եղանակը

Գործարկել release հենանիշերը Native-ում կամ Wasm-GC-ում․

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Գործարկել հենանիշային սկրիպտի միջոցով և արտածել համեմատական գծապատկեր կամ վերլուծել ծանրաբեռնված հատվածները․

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Գնահատման ցուցանիշները

- `push_u32_le_4k` / `push_u64_le_4k`․ little-endian կարգի 32-բիթ և 64-բիթ աննշան ամբողջ թվերի խմբային գրում
- `push_bytes_64k` / `push_utf8_4k`․ բայթերի մեծ սլայսերի հավելում և ASCII/UTF-8 տողերի կոդավորմամբ գրում
- `frame_mux_4k`․ երկարության հետագա լրացմամբ (`patch_uint32_le`) բազմաթիվ կադրերի բինար փաթեթների մուլտիպլեքսային գրում
- `find_byte_4k` / `find_crlf_4k`․ `ReadBuf`-ի միջոցով մեկ բայթի (`\n`) և տողի անցման (`\r\n`) արագ սկանավորում
- `parse_i64_64x18`․ `ReadBuf::parse_ascii_int64`-ի միջոցով ASCII տասնորդական ամբողջ թվերի խմբային վերլուծում
