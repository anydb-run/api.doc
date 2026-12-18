# buf

Bibliotek för skalbar nollkopierad bytebuffert, glidande strömläsbuffert och läsning/skrivning av heltal i både little-endian och big-endian, med stöd för Native, Wasm-GC, Wasm och JS.

Använder `FixedArray[Byte]` som underliggande kontinuerlig lagring. Skrivsidans `ByteBuf` erbjuder inline-skrivning av heltal och återfyllnad på plats, medan lässidans `ReadBuf` tillhandahåller ett glidande fönster med amorterad linjär tid samt nollkopierad hämtning av heltal, ASCII, UTF-8 och radavgränsare. Vid inaktivitet minskas bufferten och minnet återlämnas.

## Användarexempel

Importera i `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Använd `ByteBuf` för att bygga binära meddelanden och fylla i längden, samt `ReadBuf` för att strömparsa datapaket:

```moonbit
// Skapa en skrivbuffert med en angiven kapacitet och skriv sekventiellt en identifierare, en platshållarlängd och nyttolast
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Använd en glidande läsbuffert för att inkrementellt läsa fält och radavgränsare
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Gränssnittsbeskrivning

### Skrivbuffert

- `ByteBuf(capacity?)`: Skapar en skrivbuffert med en valfri initial kapacitet
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Hämtar antalet skrivna bytes, den underliggande kapaciteten samt `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Återanvänder bufferten, justerar längden eller minskar den vid inaktivitet
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Lägger till en enskild byte, ett segment med fast längd, en `BytesView`, UTF-8-text samt ett tiotal heltal utan allokering
- `utf8_byte_length(text)`: Beräknar utan allokering den UTF-8-längd som motsvarar `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Little-endian-heltalsappendning och på-plats-bakfillning
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: Big-endian-heltalsappendning och på-plats-bakfillning
- `view()` / `to_bytes()`: Returnerar en nollkopierad `BytesView` över det skrivna intervallet eller exporterar en oföränderlig `Bytes`

### Glidande läspuffert

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: Skapar en strömlinjad läspuffert med permanent kapacitet och övre gräns för inaktiv återvinning
- `push(chunk)` / `consume(n)` / `clear()`: Appenderar block, flyttar konsumtionsfönstret framåt och krymper tillbaka till den permanenta kapaciteten när konsumtionen nått noll efter att gränsen överskridits
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: Frågar det olästa fönstret, stöder indexbaserad läsning, nollkopierade vy-skivor och bytesextraktion
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: Nollkopierad läsning av big-endian- och little-endian-heltal
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: SWAR-baserad nollallokerande tolkning av tecknade decimala ASCII-heltal med overflowkontroll
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: Nollkopierad ASCII-verifiering, skiftlägesignoreraande jämförelse och strängavkodning
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: Hittar positioner för enskilda bytes, CRLF och tomma rader

### Verktyg för fasta buffertar och text-byte-omvandling

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: Läser heltal från en angiven offset i en `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: Direkt little-endian läsning och skrivning för `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Tvåvägsomvandling mellan Latin-1-bytes och enbytes-JS-strängar

## Prestanda-utvärdering

${ ./bench.md }

Källkoden för utvärdering och ritskript finns i [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
