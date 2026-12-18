# buf

Զրոյական պատճենմամբ ընդլայնվող բայթային բուֆերների, սահող հոսքային կարդացման բուֆերների և մեծ/փոքր կարգով ամբողջ թվերի կարդացման-գրման գրադարան, որը միաժամանակ աջակցում է Native, Wasm-GC, Wasm և JS թիրախներին։

Ինչպես հիմնական շարունակական պահոց օգտագործվում է `FixedArray[Byte]`-ը։ Գրման կողմի `ByteBuf`-ը ապահովում է ամբողջ թվերի ինլայն գրում և տեղում լրացում, իսկ կարդացման կողմի `ReadBuf`-ը՝ միջինում գծային ժամանակով սահող պատուհան, զրոյական պատճենմամբ ամբողջ թվերի, ASCII-ի, UTF-8-ի և տողերի բաժանիչների որոնում, ինչպես նաև անգործածության դեպքում ծավալի կրճատում և հիշողության վերադարձ։

## Օգտագործման օրինակ

Իմպորտել `moon.pkg`-ում՝

```moonbit
import {
  "anydb/api/buf",
}
```

Կիրառել `ByteBuf`-ը բինար հաղորդագրությունների կազմման և երկարության լրացման համար, `ReadBuf`-ը՝ տվյալների փաթեթների հոսքային վերլուծության համար՝

```moonbit
// Ստեղծել գրման բուֆեր՝ ըստ ծավալի հուշումների, հաջորդականորեն գրել նշանակիչը, զբաղեցված երկարությունը և բեռը
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Օգտագործել սահող կարդացման բուֆերը՝ դաշտերն ու տողերի բաժանիչները աստիճանաբար կարդալու համար
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Միջերեսի նկարագրություն

### Գրման բուֆեր

- `ByteBuf(capacity?)`․ գրման բուֆեր ստեղծել՝ ըստ պարտադիր չէ սկզբնական ծավալի
- `length()` / `capacity()` / `is_empty()` / `raw_data()`․ ստուգել գրված բայթերի քանակը, հիմնական ծավալը և `FixedArray[Byte]`-ը
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`․ բուֆերը վերօգտագործել, կարգավորել երկարությունը կամ անգործածության դեպքում կրճատել ծավալը
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`․ ավելացնել մեկ բայթ, հաստատուն երկարության զանգվածի հատված, `BytesView`, UTF-8 տեքստ և առանց հատկացման տասնորդական ամբողջ թիվ
- `utf8_byte_length(text)`․ առանց հատկացման հաշվարկել UTF-8 երկարությունը, որը համապատասխանում է `write_string_utf8`-ի բայթերին
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`․ փոքր կարգով ամբողջ թվերի ավելացում և տեղում լրացում
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`․ մեծ կարգով ամբողջ թվերի ավելացում և տեղում լրացում
- `view()` / `to_bytes()`․ վերադարձնել գրված հատվածի զրոյական պատճենմամբ `BytesView` կամ արտահանել անփոփոխ `Bytes`

### Սահող կարդացման բուֆեր

- `ReadBuf(warm_capacity?, max_idle_capacity?)`․ ստեղծել հոսքային կարդացման բուֆեր՝ մշտական ծավալով և անգործածության վերադարձի առավելագույն սահմանով
- `push(chunk)` / `consume(n)` / `clear()`․ ավելացնել հատվածներ, շարժել կարդացման պատուհանը առաջ և, երբ սահմանը գերազանցվի ու կարդացվածը զրոյացվի, կրճատել ծավալը՝ վերադառնալով մշտական ծավալին
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`․ ստուգել չկարդացված պատուհանը, ապահովել ըստ ինդեքսի կարդացում, զրոյական պատճենմամբ տեսքի կտրվածքներ և բայթերի արտահանում
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`․ առանց պատճենման մեծ և փոքր կարգով ամբողջ թվերի կարդացում
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`․ SWAR-ի վրա հիմնված՝ առանց հատկացման նշանավոր տասնորդական ASCII ամբողջ թվի վերլուծում և գերհոսքի ստուգում
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`․ զրոյական պատճենմամբ ASCII ստուգում, մեծ-փոքր տառերից անկախ համեմատություն և տեքստի ապակոդավորում
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`․ գտնել մեկ բայթի, CRLF-ի և դատարկ տողի բաժանիչների դիրքերը

### Հաստատուն բուֆերների և տեքստային բայթերի փոխակերպման գործիքներ

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`․ `BytesView`-ում տրված շեղման վայրում ամբողջ թիվ կարդալ
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`․ `FixedArray[Byte]`-ի համար փոքր կարգով ուղղակի կարդացում և գրում
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`․ Latin-1 բայթերի և մեկբայթանի JS տեքստերի երկկողմանի փոխակերպում

## Փորձարկում

${ ./bench.md }

Փորձարկման սկզբնաղբյուրը և գծապատկերների սկրիպտը տես [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench)։
