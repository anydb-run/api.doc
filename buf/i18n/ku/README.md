# buf

Pirtûkxaneya tampona byte-ên berfirehbar a bêkopî, xwendina herikbar a pencereyê ya herikbar û xwendin-nivîsandina hejmarên întegre yên little-endian û big-endian e, ku di heman demê de armancên Native, Wasm-GC, Wasm û JS piştgirî dike.

`FixedArray[Byte]` wekî depokirina domdar a binerdî bi kar tîne; aliyê nivîsandinê yê `ByteBuf` nivîsandina hejmarên întegre ya inline û tijekirina cihê xwe pêşkêş dike, aliyê xwendinê yê `ReadBuf` jî pencereya herikbar a bi dema xêzî ya navîn û dîtina hejmarên întegre, ASCII, UTF-8 û veqetînerên rêzê bêkopî pêşkêş dike, û dema bêkar dimîne kapasîteya wê kêm dike û bîranînê vedigerîne.

## Mînakên bikaranînê

Di `moon.pkg` de têkevine:

```moonbit
import {
  "anydb/api/buf",
}
```

Bi `ByteBuf` peyama binary ava bikin û dirêjahiya wê tijî bikin, bi `ReadBuf` jî pakêtên daneyan bi awayê herikbar şîrove bikin:

```moonbit
// Bi kapasîteya pêşniyarkirî tampona nivîsandinê ava bikin, nîşander, dirêjahiya cihgir û barê bikaranînê bi rêzê binivîsin
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Bi tampona xwendinê ya herikbar qad û veqetînerên rêzê bi zêdekirinê bixwînin
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Şiroveya navgînan

### Tampona nivîsandinê

- `ByteBuf(capacity?)`: Bi kapasîteya destpêkê ya vebijarkî tampona nivîsandinê ava dike
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Hejmara byte-ên hatine nivîsandin, kapasîteya binerdî û `FixedArray[Byte]` dipirse
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Tamponê ji nû ve bi kar tîne, dirêjahiyê sererast dike an jî dema bêkar dimîne kapasîteya wê kêm dike
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Byte-yek, parçeyên rêzika bi dirêjahiya sabît, `BytesView`, nivîsa UTF-8 û hejmarên întegre yên ondecimalî bê veqetandin zêde dike
- `utf8_byte_length(text)`: Dirêjahiya UTF-8-ê ya ku bi byte-ên `write_string_utf8` re hevaheng e bê veqetandin hesab dike
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Hejmarên întegre yên little-endian zêde dike û li cihê xwe tijî dike
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`：Zêdekirina întegereyên big-endian û vegerandina li cihê xwe
- `view()` / `to_bytes()`：Veguhertina `BytesView`-eke bê-kopya ya navbera nivîsandî an jî derxistina `Bytes`-eke neguhêr

### Tampona xwendina şemitok

- `ReadBuf(warm_capacity?, max_idle_capacity?)`：Tampona xwendina herikbar a bi kapasîteya herdemî û sînorê vegerandina valahiyê diafirîne
- `push(chunk)` / `consume(n)` / `clear()`：Parçeyan zêde dike, pencera xwarinê pêş dike, û piştî derbasbûna sînorê, gava xwarin digihîje sifirê, kapasîteyê dîsa dixe kapasîteya herdemî
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`：Pirsîna pencera nexwendî, piştgiriya xwendina bi indeksê, parçekirina dîmenê bê-kopya û derxistina byteyan
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`：Xwendina bê-kopya ya întegereyên big-endian û little-endian
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`：Analîzkirina întegereyên ASCII yên ondar yên desîmal bê-veqetandinê li ser bingeha SWAR û kontrola zêdebûnê
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`：Kontrola ASCII ya bê-kopya, berawirdkirina bê-baldana mezin û biçûk û şîrovekirina stranan
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`：Dîtina cihên veqetînerên byteyekê, CRLF û rêzên vala

### Amûrên tampona sabît û veguherandina byteyên nivîsê

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`：Xwendina întegereyên li ofseta diyarkirî ya `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`：Xwendin û nivîsandina rasterast a little-endian ji bo `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`：Veguherandina duyalema ya byteyên Latin-1 û stranan JS yên yek-byte

## Nirxandina performansê

${ ./bench.md }

Koda çavkaniyê ya nirxandinê û skriptên xêzkirinê li [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) bide ber.
