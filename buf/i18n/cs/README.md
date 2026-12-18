# buf

Knihovna škálovatelných bajtových bufferů s nulovým kopírováním, posuvných streamovacích čtecích bufferů a čtení/zápisu celých čísel v malém i velkém endiánu, podporující současně cíle Native, Wasm-GC, Wasm a JS.

Jako základní souvislé úložiště používá `FixedArray[Byte]`. Na zápisné straně poskytuje `ByteBuf` inline zápis celých čísel a zpětné vyplnění na místě, zatímco na čtecí straně nabízí `ReadBuf` posuvné okno s amortizovanou lineární časovou náročností a vyhledávání celých čísel, ASCII, UTF-8 a řádkových oddělovačů bez kopírování. Při nečinnosti zmenšuje velikost a vrací paměť.

## Příklady použití

Importujte do `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Pomocí `ByteBuf` sestavte binární zprávu a doplňte její délku; pomocí `ReadBuf` pak streamově analyzujte datové balíky:

```moonbit
// Vytvořte zápisný buffer podle navržené kapacity a postupně do něj zapište identifikátor, zástupnou délku a užitečná data
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Pomocí posuvného čtecího bufferu postupně načítejte pole a řádkové oddělovače
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Popis rozhraní

### Zápisný buffer

- `ByteBuf(capacity?)`: Vytvoří zápisný buffer s volitelnou počáteční kapacitou
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Vrací počet zapsaných bajtů, základní kapacitu a `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Opětovně využije buffer, upraví jeho délku nebo jej při nečinnosti zmenší
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Přidá jeden bajt, úryvek pole pevné délky, `BytesView`, text v UTF-8 a desetinné celé číslo bez alokace
- `utf8_byte_length(text)`: Bez alokace vypočítá délku v UTF-8 odpovídající bajtům zapsaným pomocí `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Přidá celé číslo v malém endiánu nebo jej zpětně vyplní na místě
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: Přidá celé číslo ve velkém endiánu nebo jej zpětně vyplní na místě
- `view()` / `to_bytes()`: Vrací `BytesView` bez kopírování pro již zapsaný rozsah nebo exportuje nezměnný `Bytes`

### Posuvný čtecí buffer

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: Vytvoří streamovací čtecí buffer s trvalou kapacitou a horní mezí pro uvolňování paměti při nečinnosti
- `push(chunk)` / `consume(n)` / `clear()`: Přidá další úryvek, posune spotřebovací okno dopředu a po překročení limitu a vynulování spotřeby zmenší buffer zpět na trvalou kapacitu
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: Vrací dosud nepřečtené okno, umožňuje čtení podle indexu, vytváří pohledy bez kopírování a extrahuje bajty
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: Čte celá čísla bez kopírování ve velkém i malém endiánu
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: Provádí bezalokační analýzu znaménkového desetinného ASCII celého čísla pomocí SWAR a ověřuje přetečení
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: Provádí kontrolu ASCII bez kopírování, porovnání bez rozlišování velkých a malých písmen a dekódování řetězce
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: Vyhledává pozici jednoho bajtu, CRLF nebo prázdného řádku

### Nástroje pro pevné buffery a převod textu na bajty

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: Čte celé číslo v daném offsetu v `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: Přímé čtení a zápis v malém endiánu pro `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Dvoucestný převod mezi bajty Latin-1 a jednobytkovými řetězci JS

## Vyhodnocení výkonu

${ ./bench.md }

Zdrojový kód benchmarků a skripty pro vykreslování najdete v [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
