# crc

Biblioteca de comprobación de redundancia cíclica implementada integramente en MoonBit, compatible cos obxectivos Native, Wasm-GC, Wasm e JS.

Inclúe CRC16-XMODEM, CRC16-CCITT-FALSE, así como CRC32 e CRC32C optimizados mediante táboas paralelas; tamén ofrece un calculador incremental por fluxos e unha interface para combinar matrices GF(2).

## Exemplos de uso

Engade en `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Calcula a suma de verificación dunha soa vez ou por bloques incrementais e combínaas:

```moonbit
// Calcula CRC16-XMODEM, CRC32 e CRC32C dunha soa vez
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Reinicia e reutiliza tras o cálculo incremental por bloques
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Combina as sumas de verificación de dous fragmentos de datos sen necesidade do texto orixinal
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritmos e características

- Todas as interfaces aceptan `BytesView`, polo que a lectura por fragmentos non require copias.
- CRC32 e CRC32C empregan un bucle principal baseado en táboas por fragmentos, procesando varios bytes en cada iteración para mellorar o rendemento con grandes volumes de datos.
- `crc32_combine` e `crc32c_combine` baséanse na potenciación rápida de matrices GF(2) para combinar sumas de verificación por fragmentos en tempo logarítmico.

## Descrición das interfaces

### Sumas de verificación de dezaseis bits

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: calcula dunha soa vez o CRC16-XMODEM dun fragmento de bytes ou dunha cadea ASCII pura (o valor inicial é todo cero; axeitado para o hash de ranuras de clúster).
- `crc16_ccitt(data)`: calcula dunha soa vez o CRC16-CCITT-FALSE.
- `Crc16::xmodem()` / `Crc16::ccitt()`: constrúe un calculador incremental que se usa con `update(chunk)`, `finalize()` e `reset()`.

### Sumas de verificación de trinta e dous bits

- `crc32(data)` / `crc32c(data)`: calcula dunha soa vez as sumas de verificación IEEE 802.3 e Castagnoli.
- `Crc32::ieee()` / `Crc32::castagnoli()`: constrúe un calculador incremental que se usa con `update(chunk)`, `finalize()` e `reset()`.
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: combina dúas sumas de verificación adxacentes na suma de verificación dos datos concatenados.

O código fonte e as probas están en [crc](https://github.com/anydb-run/api/tree/main/crc).
