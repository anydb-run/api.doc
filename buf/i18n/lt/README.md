# buf

Nulinio kopijavimo plėtojamas baitų buferis, slystantis srautinio skaitymo buferis ir mažojo bei didžiojo pabaigos sveikųjų skaičių skaitymo-rašymo biblioteka, palaikanti Native, Wasm-GC, Wasm ir JS tikslus.

Kazim bazinį vientisą saugojimą naudojamas `FixedArray[Byte]`; rašymo pusės `ByteBuf` suteikia integruotą sveikųjų skaičių rašymą ir pildymą vietoje, o skaitymo pusės `ReadBuf` – amortizuotai linijiniu laiku veikiantį slystantį langą bei nulinio kopijavimo sveikųjų skaičių, ASCII, UTF-8 ir eilučių ribotuvų paiešką, o neaktyvumo metu sumažina talpą ir atiduoda atmintį.

## Naudojimo pavyzdys

Įtraukite į `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Naudokite `ByteBuf` dvejetainiam pranešimui surinkti ir ilgio reikšmei pakeisti vietoje, o `ReadBuf` – paketų duomenims srautiškai analizuoti:

```moonbit
// Sukurti rašymo buferį pagal nurodytą talpą ir nuosekliai įrašyti žymenį, užpildymo ilgį bei naudingąjį krūvį
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Naudoti slystantį skaitymo buferį laipsniškai skaityti laukus ir eilučių ribotuvus
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Sąsajų aprašymas

### Rašymo buferis

- `ByteBuf(capacity?)`: sukuria rašymo buferį su neprivaloma pradine talpa
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: grąžina įrašytų baitų skaičių, bazinę talpą ir `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: pernaudoja buferį, keičia ilgį arba neaktyvumo metu sumažina talpą
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: prideda vieną baitą, fiksuoto ilgio masyvo fragmentą, `BytesView`, UTF-8 tekstą ir dešimtainį sveikąjį skaičių be papildomo atminčių skyrimo
- `utf8_byte_length(text)`: be papildomo atminčių skyrimo apskaičiuoja UTF-8 ilgį, atitinkantį `write_string_utf8` įrašomus baitus
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: mažojo pabaigos sveikųjų skaičių pridėjimas ir pildymas vietoje
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: didžiojo pabaigos sveikųjų skaičių pridėjimas ir pildymas vietoje
- `view()` / `to_bytes()`: grąžina nulinio kopijavimo `BytesView` į jau įrašytą sritį arba eksportuoja nekintamą `Bytes`

### Slystantis skaitymo buferis

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: sukuria srautinį skaitymo buferį su nuolatine talpa ir neaktyvumo atkūrimo riba
- `push(chunk)` / `consume(n)` / `clear()`: prideda fragmentą, perkelia vartojimo langą pirmyn, o viršijus ribą ir ištuštinus vartojimą – sumažina talpą iki nuolatinės
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: grąžina neskaito lango dydį, talpą ir ar buferis tuščias, leidžia skaityti pagal indeksą, kurti nulinio kopijavimo vaizdus ir išskirti baitus
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: be kopijų didžiojo ir mažojo pabaigos sveikųjų skaičių skaitymas
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: remiamasis SWAR be atminčių skyrimo žymėtų dešimtainių ASCII sveikųjų skaičių analizė ir perpildymo patikra
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: nulinio kopijavimo ASCII patikra, palyginimas nepaisant didžiųjų ir mažųjų raidžių bei dekodavimas į eilutę
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: vieno baito, CRLF ir tuščios eilutės padėčių paieška

### Fiksuoto talpo ir teksto bei baitų konvertavimo įrankiai

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: sveikųjų skaičių skaitymas iš nurodyto `BytesView` poslinkio
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: tiesioginis mažojo pabaigos skaitymas ir rašymas į `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: dvikryptis Latin-1 baitų ir vienbaidžių JS eilučių konvertavimas

## Našumo vertinimas

${ ./bench.md }

Vertinimo šaltinio kodą ir diagramų kūrimo skriptus rasite [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
