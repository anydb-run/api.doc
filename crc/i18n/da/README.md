# crc

Et CRC-bibliotek implementeret rent i MoonBit, som understøtter målene Native, Wasm-GC, Wasm og JS.

Indbygget CRC16-XMODEM, CRC16-CCITT-FALSE samt CRC32 og CRC32C optimeret med parallele tabelopslag, og der tilbydes en inkrementel strømberegner og et interface til GF(2)-matrixsammenføjning.

## Brugseksempel

Importér i `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Beregn én gang eller inkrementelt i blokke, og slå checksummene sammen:

```moonbit
// Beregn CRC16-XMODEM, CRC32 og CRC32C én gang
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Efter inkrementel beregning i blokke: reset og genbrug
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Slå checksummene for to datastykker sammen uden at kende originaldataene
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritmer og funktioner

- Alle interfaces tager imod `BytesView`, så fragmenteret læsning kræver ingen kopiering
- CRC32 og CRC32C bruger en hovedløkke med slice-baseret tabelopslag, hvor hver iteration behandler flere bytes for at øge gennemstrømningen for store datamængder
- `crc32_combine` og `crc32c_combine` bygger på hurtig potensberegning af GF(2)-matricer og slår segmenterede checksumme sammen i logaritmisk tid

## Interfacebeskrivelse

### 16-bit checksum

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: Beregn CRC16-XMODEM én gang for et byteslice eller en ren ASCII-streng (startværdien er alle nuller; egnet til klynge-slot-hashing)
- `crc16_ccitt(data)`: Beregn CRC16-CCITT-FALSE én gang
- `Crc16::xmodem()` / `Crc16::ccitt()`: Konstruer en inkrementel beregner, som bruges sammen med `update(chunk)`, `finalize()`, `reset()`

### 32-bit checksum

- `crc32(data)` / `crc32c(data)`: Beregn IEEE 802.3- og Castagnoli-checksummene én gang
- `Crc32::ieee()` / `Crc32::castagnoli()`: Konstruer en inkrementel beregner, som bruges sammen med `update(chunk)`, `finalize()`, `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: Slå checksummene for to tilstødende datastykker sammen til checksummet for den sammensatte data

Se kildekode og test i [crc](https://github.com/anydb-run/api/tree/main/crc).
