# buf

Biblioteca de búferes de bytes escalables con copia cero, lectura por fluxo cunha ventá deslizante e lectura/escritura de enteiros en little-endian e big-endian, compatible simultaneamente cos obxectivos Native, Wasm-GC, Wasm e JS.

Emprega `FixedArray[Byte]` como almacenamento contiguo subxacente. O `ByteBuf` do lado da escritura ofrece inserción inline de enteiros e recheo no lugar, mentres que o `ReadBuf` do lado da lectura proporciona unha ventá deslizante con tempo lineal amortizado e recuperación con copia cero de enteiros, ASCII, UTF-8 e delimitadores de liña; ademais, reduce a súa capacidade e libera memoria cando queda inactivo.

## Exemplos de uso

Importar en `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Usar `ByteBuf` para compor mensaxes binarias e rechear a súa lonxitude, e `ReadBuf` para analizar paquetes de datos en fluxo:

```moonbit
// Crea un búfer de escritura segundo a capacidade indicada e escribe en secuencia o identificador, a lonxitude do marcador de posición e a carga útil
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Usa o búfer de lectura deslizante para ler incrementalmente os campos e os delimitadores de liña
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Descrición das interfaces

### Búfer de escritura

- `ByteBuf(capacity?)`: crea un búfer de escritura cunha capacidade inicial opcional
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: consulta os bytes xa escritos, a capacidade subxacente e o `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: reutiliza o búfer, axusta a súa lonxitude ou redúcea cando está inactivo
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: engade un único byte, un fragmento de array de lonxitude fixa, un `BytesView`, texto UTF-8 e un enteiro decimal sen asignación
- `utf8_byte_length(text)`: calcula sen asignación a lonxitude UTF-8 equivalente aos bytes de `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: engade enteiros little-endian e rechea no lugar
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: engade enteiros big-endian e rechea no lugar
- `view()` / `to_bytes()`: devolve un `BytesView` con copia cero do intervalo xa escrito ou exporta un `Bytes` inmutable

### Búfer de lectura deslizante

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: crea un búfer de lectura por fluxo cunha capacidade permanente e un límite superior de recuperación cando está inactivo
- `push(chunk)` / `consume(n)` / `clear()`: engade fragmentos, despraza cara adiante a ventá de consumo e, cando o consumo excede o límite e se reinicia a cero, reduce a capacidade ata a permanente
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: consulta a ventá non lida, permite a lectura por índice, a creación de vistas con copia cero e a extracción de bytes
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: le enteiros big-endian e little-endian sen copia
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: analiza enteiros ASCII decimais con signo e verifica o desbordamento sen asignación mediante SWAR
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: verifica ASCII con copia cero, compara ignorando maiúsculas e minúsculas e decodifica cadeas
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: busca a posición dun único byte, de CRLF e de liñas baleiras

### Ferramentas para búferes fixos e conversión de bytes a texto

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: le enteiros nun `BytesView` a partir dun desprazamento especificado
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: lectura e escritura directas little-endian sobre `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: converte bidireccionalmente entre bytes Latin-1 e cadeas JS dun só byte

## Avaliación do rendemento

${ ./bench.md }

O código fonte das probas e os scripts de trazado atópanse en [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
