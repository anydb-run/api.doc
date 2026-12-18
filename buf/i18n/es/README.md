# buf

Biblioteca de búferes de bytes escalables con copia cero, búfer de lectura en flujo con ventana deslizante y lectura/escritura de enteros en little-endian y big-endian, con soporte simultáneo para los objetivos Native, Wasm-GC, Wasm y JS.

Usa `FixedArray[Byte]` como almacenamiento contiguo subyacente; en el lado de escritura, `ByteBuf` ofrece escritura inline de enteros y relleno in situ, mientras que en el lado de lectura, `ReadBuf` proporciona una ventana deslizante con tiempo lineal amortizado y búsqueda de enteros, ASCII, UTF-8 y delimitadores de línea con copia cero, además de reducir el tamaño y devolver memoria al volver a un estado inactivo.

## Ejemplos de uso

Importar en `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Usar `ByteBuf` para ensamblar mensajes binarios y rellenar la longitud, y `ReadBuf` para analizar paquetes de datos en flujo:

```moonbit
// Crear un búfer de escritura según la capacidad sugerida y escribir secuencialmente el identificador, la longitud provisional y la carga útil
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Usar un búfer de lectura deslizante para leer de forma incremental campos y delimitadores de línea
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Descripción de la interfaz

### Búfer de escritura

- `ByteBuf(capacity?)`: crea un búfer de escritura con una capacidad inicial opcional
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: consulta el número de bytes escritos, la capacidad subyacente y el `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: reutiliza el búfer, ajusta su longitud o reduce su tamaño cuando está inactivo
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: añade un solo byte, un fragmento de array de longitud fija, un `BytesView`, texto UTF-8 y un entero decimal sin asignación
- `utf8_byte_length(text)`: calcula sin asignación la longitud UTF-8 equivalente en bytes a la de `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: añade enteros little-endian y los rellena in situ
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: añade enteros big-endian y los rellena in situ
- `view()` / `to_bytes()`: devuelve un `BytesView` de copia cero del intervalo ya escrito o exporta un `Bytes` inmutable

### Búfer de lectura deslizante

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: crea un búfer de lectura en flujo con una capacidad permanente y un límite de recuperación en estado inactivo
- `push(chunk)` / `consume(n)` / `clear()`: añade fragmentos, avanza la ventana de consumo y, cuando tras superar el límite el consumo vuelve a cero, reduce el tamaño hasta la capacidad permanente
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: consulta la ventana no leída, permite lectura por índice, vistas y cortes de copia cero y extracción de bytes
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: lectura de enteros big-endian y little-endian sin copia
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: análisis y comprobación de desbordamiento de enteros ASCII decimales con signo mediante SWAR y sin asignación
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: comprobación ASCII de copia cero, comparación sin distinguir mayúsculas y minúsculas y decodificación de cadenas
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: busca la posición de un solo byte, de CRLF y de separadores de línea vacía

### Herramientas para búferes fijos y conversión entre texto y bytes

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: lee enteros en el desplazamiento especificado de un `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: lectura y escritura directas little-endian sobre `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: conversión bidireccional entre bytes Latin-1 y cadenas JS de un solo byte

## Evaluación de rendimiento

${ ./bench.md }

El código fuente de la evaluación y el script de trazado se encuentran en [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
