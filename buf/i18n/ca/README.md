# buf

Biblioteca de búfers de bytes escalables amb zero-còpia, lectura per flux amb finestra lliscant i lectura/escritura d'enters en format little-endian i big-endian, compatible amb els objectius Native, Wasm-GC, Wasm i JS.

Utilitza `FixedArray[Byte]` com a emmagatzematge contigu subjacent. El costat d'escritura, `ByteBuf`, ofereix escriptura inline d'enters i actualització in situ; el costat de lectura, `ReadBuf`, proporciona una finestra lliscant amb temps lineal amortitzat i recuperació sense còpia d'enters, ASCII, UTF-8 i delimitadors de línia, i redueix i retorna la memòria quan queda inactiu.

## Exemples d'ús

Importeu-ho a `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Utilitzeu `ByteBuf` per muntar missatges binaris i actualitzar-ne la longitud, i `ReadBuf` per analitzar paquets de dades en flux:

```moonbit
// Crea un búfer d'escritura segons la capacitat suggerida i escriu seqüencialment l'identificador, la longitud del marcador de posició i la càrrega útil
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Utilitza un búfer de lectura lliscant per llegir incrementalment els camps i els delimitadors de línia
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Documentació de les interfícies

### Búfer d'escritura

- `ByteBuf(capacity?)`: crea un búfer d'escritura amb una capacitat inicial opcional
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: consulta el nombre de bytes escrits, la capacitat subjacent i el `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: reutilitza el búfer, ajusta-ne la longitud o el redueix quan queda inactiu
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: afegeix un sol byte, un fragment d'array de longitud fixa, un `BytesView`, text UTF-8 i un enter decimal sense allocació
- `utf8_byte_length(text)`: calcula sense allocació la longitud UTF-8 coherent amb els bytes de `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: afegeix enters little-endian i els actualitza in situ
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: afegeix enters big-endian i els actualitza in situ
- `view()` / `to_bytes()`: retorna una `BytesView` sense còpia de l'àmbit escrit o exporta un `Bytes` immutable

### Búfer de lectura lliscant

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: crea un búfer de lectura per flux amb capacitat persistent i un límit màxim de recuperació en inactivitat
- `push(chunk)` / `consume(n)` / `clear()`: afegeix fragments, desplaça cap endavant la finestra de consum i, quan el consum supera el límit i es reinicia, redueix la capacitat fins a la persistent
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: consulta la finestra no llegida, permet la lectura per índex, la creació de vistes sense còpia i l'extracció de bytes
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: llegeix enters big-endian i little-endian sense còpia
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: analitza sense allocació enters ASCII decimals amb signe mitjançant SWAR i comprova el vessament
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: comprova ASCII sense còpia, compara ignorant la caixa i descodifica cadenes
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: busca la posició d'un byte, CRLF o línia en blanc

### Eines per a búfers fixos i conversió de bytes de text

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: llegeix enters en un desplaçament especificat dins d'un `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: lectura i escritura directa little-endian sobre `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: conversió bidireccional entre bytes Latin-1 i cadenes JS d'un sol byte

## Avaluació de rendiment

${ ./bench.md }

El codi font de les proves i els scripts de gràfics es troben a [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
