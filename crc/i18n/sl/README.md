# crc

Knjižnica za ciklično preverjanje redundance, povsem implementirana v MoonBitu, ki podpira tarže Native, Wasm-GC, Wasm in JS.

Vgrajeni so CRC16-XMODEM, CRC16-CCITT-FALSE ter CRC32 in CRC32C s paralelnim iskanjem po tabelah; na voljo sta tudi inkrementalni pretakalni izračunavalec in vmesnik za združevanje matrik GF(2).

## Primer uporabe

Vnesite v `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Enkratni izračun ali inkrementalno izračunavanje po blokih in združevanje kontrolnih vsot:

```moonbit
// Enkratni izračun CRC16-XMODEM, CRC32 in CRC32C
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Ponovna uporaba po inkrementalnem izračunavanju po blokih in ponastavitvi
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Združevanje kontrolnih vsot dveh podatkovnih segmentov brez izvirnih podatkov
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritmi in značilnosti

- Vsi vmesniki sprejemajo `BytesView`; branje po kosih ne zahteva kopiranja
- CRC32 in CRC32C uporabljata glavni cikel z iskanjem po tabelah, razdeljenim na segmente; vsaka iteracija hkrati obdeluje več bajtov, s čimer se poveča prepustnost pri velikih podatkovnih blokih
- `crc32_combine` in `crc32c_combine` temeljita na hitri potenci matrike GF(2) in v logaritmičnem času združita kontrolni vsoti segmentov

## Opis vmesnikov

### Šestnajstbitno preverjanje

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: enkratno izračunata CRC16-XMODEM za rezino bajtov oziroma za niz čistega ASCII-ja (začetna vrednost je polna ničla, primerno za hashe slotov klasterja)
- `crc16_ccitt(data)`: enkratno izračuna CRC16-CCITT-FALSE
- `Crc16::xmodem()` / `Crc16::ccitt()`: ustvarita inkrementalni izračunavalec, ki se uporablja skupaj z `update(chunk)`, `finalize()` in `reset()`

### Tridesetdvojbite preverjanje

- `crc32(data)` / `crc32c(data)`: enkratno izračunata kontrolni vsoti IEEE 802.3 oziroma Castagnoli
- `Crc32::ieee()` / `Crc32::castagnoli()`: ustvarita inkrementalni izračunavalec, ki se uporablja skupaj z `update(chunk)`, `finalize()` in `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: združita kontrolni vsoti sosednjih dveh segmentov v kontrolno vsoto združenih podatkov

Izvirno kodo in teste najdete v [crc](https://github.com/anydb-run/api/tree/main/crc).
