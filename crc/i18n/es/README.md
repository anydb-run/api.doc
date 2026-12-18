# crc

Biblioteca de comprobación de redundancia cíclica implementada íntegramente en MoonBit, compatible con los objetivos Native, Wasm-GC, Wasm y JS.

Incluye CRC16-XMODEM, CRC16-CCITT-FALSE, así como CRC32 y CRC32C optimizados mediante tablas de consulta paralelas. También proporciona un calculador incremental por flujo y una interfaz para combinar matrices GF(2).

## Ejemplos de uso

Importar en `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Calcular de una sola vez o realizar cálculos incrementales por bloques y combinar las sumas de comprobación:

```moonbit
// Calcular de una sola vez CRC16-XMODEM, CRC32 y CRC32C
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Reiniciar y reutilizar tras un cálculo incremental por bloques
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Combinar las sumas de comprobación de dos fragmentos de datos sin necesidad del texto original
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritmos y características

- Todas las interfaces aceptan `BytesView`, por lo que la lectura por fragmentos no requiere copias
- CRC32 y CRC32C emplean un bucle principal basado en tablas de consulta por secciones, procesando varios bytes en cada iteración para mejorar el rendimiento con grandes volúmenes de datos
- `crc32_combine` y `crc32c_combine` se basan en la exponenciación rápida de matrices GF(2) para combinar sumas de comprobación de fragmentos en tiempo logarítmico

## Descripción de las interfaces

### Comprobación de dieciséis bits

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: calcula de una sola vez el CRC16-XMODEM de un fragmento de bytes o de una cadena ASCII pura (el valor inicial es todo ceros; adecuado para el hash de ranuras de clúster)
- `crc16_ccitt(data)`: calcula de una sola vez el CRC16-CCITT-FALSE
- `Crc16::xmodem()` / `Crc16::ccitt()`: construye un calculador incremental que se utiliza junto con `update(chunk)`, `finalize()` y `reset()`

### Comprobación de treinta y dos bits

- `crc32(data)` / `crc32c(data)`: calcula de una sola vez las sumas de comprobación IEEE 802.3 y Castagnoli
- `Crc32::ieee()` / `Crc32::castagnoli()`: construye un calculador incremental que se utiliza junto con `update(chunk)`, `finalize()` y `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: combina las sumas de comprobación de dos fragmentos adyacentes en la suma de comprobación de los datos concatenados

El código fuente y las pruebas están disponibles en [crc](https://github.com/anydb-run/api/tree/main/crc).
