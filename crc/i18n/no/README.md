# crc

Et bibliotek for sirkulær redundanskontroll implementert utelukkende i MoonBit, som støtter målene Native, Wasm-GC, Wasm og JS.

Innebygd CRC16-XMODEM, CRC16-CCITT-FALSE samt CRC32 og CRC32C med parallell tabelløkning, og tilbyr en inkrementell strømberegner og et grensesnitt for sammenføyning av GF(2)-matriser.

## Bruksempel

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Beregn én gang, eller beregn inkrementelt i blokker og slå sammen kontrollsummer:

```moonbit
// Beregn CRC16-XMODEM, CRC32 og CRC32C én gang
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Nullstill og gjenbruk etter inkrementell beregning i blokker
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Slå sammen kontrollsummer for to datasegmenter uten originaldata
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritmer og funksjoner

- Alle grensesnittene aksepterer `BytesView`, og skivbasert lesing krever ingen kopiering
- CRC32 og CRC32C bruker hovedløkker med skivbasert tabelløkning og behandler flere bytes per iterasjon for å øke gjennomstrømningen av store datamengder
- `crc32_combine` og `crc32c_combine` benytter rask potensheving med GF(2)-matriser for å slå sammen kontrollsummer fra segmenter i logaritmisk tid

## Grensesnittsdokumentasjon

### Sekstenbitskontroll

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: Beregner CRC16-XMODEM én gang for en byte-seksjon eller en ren ASCII-streng (initialverdi satt til null, egnet for hasjing av klynge-slots)
- `crc16_ccitt(data)`: Beregner CRC16-CCITT-FALSE én gang
- `Crc16::xmodem()` / `Crc16::ccitt()`: Oppretter en inkrementell beregner som brukes sammen med `update(chunk)`, `finalize()` og `reset()`

### Trettiottobitskontroll

- `crc32(data)` / `crc32c(data)`: Beregner IEEE 802.3- og Castagnoli-kontrollsummer én gang
- `Crc32::ieee()` / `Crc32::castagnoli()`: Oppretter en inkrementell beregner som brukes sammen med `update(chunk)`, `finalize()` og `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: Slår sammen kontrollsummer for to tilstøtende segmenter til kontrollsummen for den sammenslåtte dataen

Se [crc](https://github.com/anydb-run/api/tree/main/crc) for kildekode og tester.
