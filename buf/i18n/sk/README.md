# buf

Rozšíriteľná knižnica pre bajtové vyrovnávacie pamäte s nulovým kopírovaním, posuvné vyrovnávacie pamäte na streamové čítanie a čítanie/zápis celočíselných hodnôt v malom aj veľkom endiáne, ktorá podporuje ciele Native, Wasm-GC, Wasm aj JS.

Ako základné súvislé úložisko používa `FixedArray[Byte]`. Na strane zápisu poskytuje `ByteBuf` inline zápis celočíselných hodnôt a dopĺňanie na pôvodné pozície; na strane čítania poskytuje `ReadBuf` posuvné okno s amortizovaným lineárnym časom a vyhľadávanie celočíselných hodnôt, ASCII, UTF-8 a deličov riadkov bez kopírovania. Keď je pamäť nečinná, zmenšuje sa a uvoľnenú pamäť vracia.

## Príklad použitia

Importujte do `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Pomocou `ByteBuf` zostavte binárnu správu a doplňte dĺžku; pomocou `ReadBuf` priebežne analyzujte paketové údaje:

```moonbit
// Vytvorte zápisnú vyrovnávaciu pamäť podľa navrhovanej kapacity a postupne do nej zapíšte identifikátor, dĺžku zástupného symbola a užitočné údaje
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Pomocou posuvnej čítacej vyrovnávacej pamäte priebežne čítajte polia a deliče riadkov
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Popis rozhraní

### Zápisná vyrovnávacia pamäť

- `ByteBuf(capacity?)`: Vytvorí zápisnú vyrovnávaciu pamäť s voliteľnou počiatočnou kapacitou
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Vráti počet zapísaných bajtov, základnú kapacitu a `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Opätovne použije vyrovnávaciu pamäť, upraví jej dĺžku alebo ju pri nečinnosti zmenší
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Pridá jeden bajt, úryvok pevnej dĺžky, `BytesView`, text v UTF-8 a desiatkové celé číslo bez alokácie
- `utf8_byte_length(text)`: Bez alokácie vypočíta dĺžku UTF-8 zodpovedajúcu počtu bajtov pri použití `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Pridá celočíselné hodnoty v malom endiáne a doplní ich na pôvodné pozície
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: Pridá celočíselné hodnoty vo veľkom endiáne a doplní ich na pôvodné pozície
- `view()` / `to_bytes()`: Vráti `BytesView` bez kopírovania pre zapísanú oblasť alebo exportuje nemenný objekt `Bytes`

### Posuvná čítacia vyrovnávacia pamäť

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: Vytvorí streamovaciu čítacu vyrovnávaciu pamäť s trvalou kapacitou a hornou hranicou uvoľňovania pri nečinnosti
- `push(chunk)` / `consume(n)` / `clear()`: Pridá nové časti, posunie spotrebné okno a po prekročení kapacity a spotrebovaní všetkých údajov zmenší pamäť späť na trvalú kapacitu
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: Vráti neprečítané okno, umožňuje čítanie podľa indexu, vytvorenie zobrazenia bez kopírovania a extrakciu bajtov
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: Číta celočíselné hodnoty vo veľkom aj malom endiáne bez kopírovania
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: Bez alokácie analyzuje znamienkové desiatkové ASCII celé číslo pomocou SWAR a overí pretečenie
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: Vykoná kontrolu ASCII bez kopírovania, porovnanie ignorujúce veľkosť písmen a dekodovanie reťazca
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: Vyhľadá pozície jednotlivých bajtov, CRLF a prázdnych riadkov

### Nástroje na prácu s pevnými vyrovnávacími pamäťami a konverziu textových bajtov

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: Prečíta celočíselné hodnoty z určeného posunu v `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: Priame čítanie a zápis v malom endiáne pre `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Obojsmerná konverzia medzi bajtmi Latin-1 a jednobajtovými reťazcami JS

## Hodnotenie výkonu

${ ./bench.md }

Kód benchmarkov a skripty na vykresľovanie grafov nájdete v [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
