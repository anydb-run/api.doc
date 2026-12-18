# buf

Nullkópiás, skálázható bájtpuffer, csúszófolyamú olvasási puffer és little-endian/big-endian egészszám-olvasó-író könyvtár, amely egyszerre támogatja a Native, Wasm-GC, Wasm és JS célokat.

Alaprétegként a `FixedArray[Byte]` folyamatos tárolást biztosít; az író oldali `ByteBuf` inline egészszám-írást és helybeni visszaillesztést kínál, az olvasó oldali `ReadBuf` pedig amortizáltan lineáris idejű csúszóablakot, valamint nullkópiás egészszám-, ASCII-, UTF-8- és sorhatároló-keresést nyújt, szabadidőben pedig visszahúzza méretét és visszaadja a memóriát.

## Használati példa

Importálás a `moon.pkg` fájlban:

```moonbit
import {
  "anydb/api/buf",
}
```

A `ByteBuf` segítségével állítsunk össze bináris üzenetet és pótoljuk vissza a hosszát, a `ReadBuf` segítségével pedig streameljük fel a csomagadatokat:

```moonbit
// Íráspuffer létrehozása a megadott kapacitással, majd az azonosító, a helyőrző hossz és a terhelés sorrendben történő írása
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Mezők és sorhatárolók fokozatos beolvasása a csúszó olvasási pufferrel
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Felületi leírás

### Íráspuffer

- `ByteBuf(capacity?)`：Opcionális kezdeti kapacitással íráspuffer létrehozása
- `length()` / `capacity()` / `is_empty()` / `raw_data()`：Az írt bájtok száma, az alapkapacitás és a `FixedArray[Byte]` lekérdezése
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`：A puffer újrafelhasználása, hosszának módosítása vagy szabadidőben történő visszahúzása
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`：Egyetlen bájtnyi adat, rögzített hosszúságú tömbrészlet, `BytesView`, UTF-8 szöveg és nullkópiás tízes egészszám hozzáadása
- `utf8_byte_length(text)`：A `write_string_utf8` által használt bájthosszal megegyező UTF-8-hossz nullkópiás kiszámítása
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`：Little-endian egészszámok hozzáadása és helybeni visszaillesztése
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`：Big-endian egészszámok hozzáadása és helybeni visszaillesztése
- `view()` / `to_bytes()`：A már írt tartomány nullkópiás `BytesView`-ének visszaadása vagy változatlan `Bytes` exportálása

### Csúszó olvasási puffer

- `ReadBuf(warm_capacity?, max_idle_capacity?)`：Folyamatos olvasási puffer létrehozása állandó kapacitással és szabadidős visszanyerési korláttal
- `push(chunk)` / `consume(n)` / `clear()`：Darabok hozzáadása, a fogyasztási ablak előrébb helyezése, valamint a fogyasztás nullázásakor a kapacitás visszahúzása az állandó értékre
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`：A még kiolvasatlan ablak lekérdezése, indexalapú olvasás, nullkópiás nézet- és bájtvágás, valamint bájtok kinyerése
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`：Big-endian és little-endian egészszámok kópiálás nélküli olvasása
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`：SWAR-alapú, nullkópiás előjelű tízes ASCII-egészszám-feldolgozás és túlcsordulás-ellenőrzés
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`：Nullkópiás ASCII-ellenőrzés, kis- és nagybetűket figyelmen kívül hagyó összehasonlítás, valamint szövegdekódolás
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`：Egyetlen bájt, CRLF és üres sor határolóhelyeinek keresése

### Rögzített puffer- és szöveg-bájtkonverziós eszközök

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`：Egészszámok olvasása a `BytesView` megadott eltolásánál
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`：Direkt little-endian olvasás és írás a `FixedArray[Byte]` számára
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`：Latin-1 bájtok és egynemű JS-sztringek kétirányú konvertálása

## Teljesítményértékelés

${ ./bench.md }

A benchmarkforráskód és a grafikonkészítő szkriptek itt találhatók: [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
