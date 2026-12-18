# crc

Knižnica cyklickej redundantnej kontroly (CRC) implementovaná výlučne v MoonBit, s podporou cielov Native, Wasm-GC, Wasm aj JS.

Integrované CRC16-XMODEM, CRC16-CCITT-FALSE, ako aj optimalizované paralelným vyhľadávaním v tabuľkách CRC32 a CRC32C; poskytuje prírastkové prúdové kalkulátory a rozhrania na kombinovanie matíc GF(2).

## Príklad použitia

Importujte do `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Jednorazový výpočet alebo prírastkový výpočet po blokoch s následným spojením kontrolných súčtov:

```moonbit
// Jednorazovo vypočítajte CRC16-XMODEM, CRC32 a CRC32C
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Po prírastkovom výpočte po blokoch resetujte a použite opäť
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Spojte kontrolné súčty dvoch úsekov dát bez potreby pôvodných dát
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritmy a vlastnosti

- Všetky rozhrania prijímajú `BytesView`, pri čítaní po fragmentoch nie je potrebná kópia
- CRC32 a CRC32C používajú hlavný cyklus s vyhľadávaním v tabuľkách po segmentoch; každá iterácia spracuje viac bajtov naraz a zvyšuje tak priepustnosť pri veľkých dátových blokoch
- `crc32_combine` a `crc32c_combine` využívajú rýchlu exponentiáciu matíc GF(2) a kombinujú kontrolné súčty úsekov v logaritmickom čase

## Popis rozhraní

### Šestnásťbitové kontrolné súčty

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: jednorazovo vypočíta CRC16-XMODEM pre reťazec bajtov alebo čisto ASCII reťazec (počiatočná hodnota je nulová, vhodné na hashe slotov v klasteri)
- `crc16_ccitt(data)`: jednorazovo vypočíta CRC16-CCITT-FALSE
- `Crc16::xmodem()` / `Crc16::ccitt()`: vytvorí prírastkový kalkulátor určený na použitie s `update(chunk)`, `finalize()` a `reset()`

### Tridsaťdva bitové kontrolné súčty

- `crc32(data)` / `crc32c(data)`: jednorazovo vypočíta kontrolné súčty IEEE 802.3 a Castagnoliho
- `Crc32::ieee()` / `Crc32::castagnoli()`: vytvorí prírastkový kalkulátor určený na použitie s `update(chunk)`, `finalize()` a `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: spojí kontrolné súčty dvoch susedných úsekov do kontrolného súčtu ich spojených dát

Zdrojový kód a testy nájdete v [crc](https://github.com/anydb-run/api/tree/main/crc).
