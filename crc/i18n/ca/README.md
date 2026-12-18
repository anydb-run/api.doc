# crc

Biblioteca de comprovació de redundància cíclica implementada íntegrament en MoonBit, compatible amb els objectius Native, Wasm-GC, Wasm i JS.

Inclou CRC16-XMODEM, CRC16-CCITT-FALSE, així com CRC32 i CRC32C optimitzats mitjançant taules de consulta paral·leles; també proporciona calculadors de flux incrementals i una interfície de fusió de matrius GF(2).

## Exemples d'ús

Importeu-lo a `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Càlcul monolític o càlcul incremental per blocs amb fusió de sumes de comprovació:

```moonbit
// Càlcul monolític de CRC16-XMODEM, CRC32 i CRC32C
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Reinicialització i reutilització després d'un càlcul incremental per blocs
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Fusió de les sumes de comprovació de dues dades sense necessitat de recuperar-ne el contingut original
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritmes i característiques

- Totes les interfícies accepten `BytesView`, de manera que la lectura per fragments no requereix còpies
- CRC32 i CRC32C utilitzen un bucle principal basat en taules de consulta per fragments, processant diversos bytes en cada iteració per millorar el rendiment amb grans volums de dades
- `crc32_combine` i `crc32c_combine` es basen en la potència ràpida de matrius GF(2) per fusionar sumes de comprovació segmentades en temps logarítmic

## Documentació de les interfícies

### Comprovació de setze bits

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: calcula monolíticament el CRC16-XMODEM d'un fragment de bytes o d'una cadena ASCII pura (el valor inicial és tot zeros; adequat per a l'hasheig de ranures de clúster)
- `crc16_ccitt(data)`: calcula monolíticament el CRC16-CCITT-FALSE
- `Crc16::xmodem()` / `Crc16::ccitt()`: construeix un calculador incremental que s'utilitza amb `update(chunk)`, `finalize()` i `reset()`

### Comprovació de trenta-dues bits

- `crc32(data)` / `crc32c(data)`: calcula monolíticament les sumes de comprovació IEEE 802.3 i Castagnoli
- `Crc32::ieee()` / `Crc32::castagnoli()`: construeix un calculador incremental que s'utilitza amb `update(chunk)`, `finalize()` i `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: fusiona dues sumes de comprovació adjacents en la suma de comprovació de les dades concatenades

El codi font i les proves es troben a [crc](https://github.com/anydb-run/api/tree/main/crc).
