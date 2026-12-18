# buf

O bibliotecă extensibilă de buffere de octeți cu copiere zero, buffer de citire în flux cu fereastră glisantă și citire/scriere de întregi în ambele ordini de octeți, care suportă simultan țintele Native, Wasm-GC, Wasm și JS.

Folosește `FixedArray[Byte]` ca stocare continuă subiacentă; pe partea de scriere, `ByteBuf` oferă scriere inline de întregi și completare în loc, iar pe partea de citire, `ReadBuf` oferă o fereastră glisantă cu timp liniar amortizat și căutare cu copiere zero de întregi, ASCII, UTF-8 și delimitatori de linie, iar la revenirea în stare inactivă reduce capacitatea și restituie memoria.

## Exemplu de utilizare

Importați în `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Folosiți `ByteBuf` pentru a asambla mesaje binare și a completa ulterior lungimea, iar `ReadBuf` pentru a analiza în flux pachetele de date:

```moonbit
// Creați bufferul de scriere conform indiciului de capacitate și scrieți secvențial identificatorul, lungimea de rezervă și încărcătura utilă
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Folosiți bufferul de citire glisant pentru a citi incremental câmpurile și delimitatorii de linie
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Descrierea interfețelor

### Buffer de scriere

- `ByteBuf(capacity?)`: Creează un buffer de scriere cu capacitate inițială opțională
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Interoghează numărul de octeți scriși, capacitatea subiacentă și `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Reutilizează bufferul, ajustează lungimea sau reduce capacitatea în stare inactivă
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Adaugă un singur octet, un fragment de tablou cu lungime fixă, `BytesView`, text UTF-8 și un întreg zecimal fără alocare
- `utf8_byte_length(text)`: Calculează fără alocare lungimea UTF-8 identică cu octeții scriși de `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Adăugare de întregi little-endian și completare în loc
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: Adăugare de întregi big-endian și completare în loc
- `view()` / `to_bytes()`: Returnează un `BytesView` cu copiere zero pentru intervalul scris sau exportă un `Bytes` imutabil

### Buffer de citire glisant

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: Creează un buffer de citire în flux cu capacitate permanentă și limită superioară de recuperare în stare inactivă
- `push(chunk)` / `consume(n)` / `clear()`: Adaugă fragmente, avansează fereastra de consum și, după depășirea limitei, când consumul ajunge la zero, reduce capacitatea înapoi la cea permanentă
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: Interoghează fereastra necitită, permite citirea prin index, decuparea vizualizării cu copiere zero și extragerea octeților
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: Citire de întregi big-endian și little-endian fără copiere
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: Analiză fără alocare a unui întreg ASCII zecimal cu semn bazată pe SWAR și verificarea depășirii
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: Verificare ASCII cu copiere zero, comparare ignorând majusculele/minusculele și decodare de șiruri
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: Caută poziția unui singur octet, a CRLF și a separatorului de linie goală

### Utilitare pentru buffere fixe și conversia octeților de text

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: Citesc întregi de la deplasarea specificată în `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: Citire și scriere directă little-endian pentru `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Conversie bidirecțională între octeți Latin-1 și șiruri JS cu un singur octet pe caracter

## Evaluarea performanței

${ ./bench.md }

Codul sursă pentru evaluare și scripturile de desenare se găsesc în [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
