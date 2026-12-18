# crc

Een volledig in MoonBit geïmplementeerde CRC-bibliotheek, die tegelijkertijd Native, Wasm-GC, Wasm en JS als doelen ondersteunt.

Ingebouwde CRC16-XMODEM en CRC16-CCITT-FALSE, evenals CRC32 en CRC32C met parallelle tabelopslag-optimisatie; bovendien worden incrementele stroomrekenaars en een GF(2)-matrix-samenvoeginterface aangeboden.

## Gebruiksvoorbeeld

Importeren in `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Eenmalig berekenen of per blok incrementaal berekenen en checksums samenvoegen:

```moonbit
// Eenmalig CRC16-XMODEM, CRC32 en CRC32C berekenen
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Per blok incrementaal berekenen, dan resetten voor hergebruik
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Checksums van twee datasegmenten samenvoegen zonder de oorspronkelijke data te kennen
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritmen en kenmerken

- Alle interfaces accepteren `BytesView`; fragmenten lezen zonder kopie
- CRC32 en CRC32C gebruiken een hoofdloop met tabelopslag per slice, waarbij per iteratie meerdere bytes tegelijk verwerkt worden voor hogere doorvoer bij grote datamengtes
- `crc32_combine` en `crc32c_combine` zijn gebaseerd op snelle GF(2)-matrix-machtverheffing en voegen segment-checksums samen in logaritmische tijd

## Interfacebeschrijving

### 16-bit checksums

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: eenmalig de CRC16-XMODEM van een byteslice of een zuivere ASCII-string berekenen（startwaarde volledig nul, geschikt voor cluster-slot-hash）
- `crc16_ccitt(data)`: eenmalig CRC16-CCITT-FALSE berekenen
- `Crc16::xmodem()` / `Crc16::ccitt()`: een incrementele rekenaar instantiëren, te gebruiken in combinatie met `update(chunk)`, `finalize()` en `reset()`

### 32-bit checksums

- `crc32(data)` / `crc32c(data)`: eenmalig de IEEE 802.3- en Castagnoli-checksums berekenen
- `Crc32::ieee()` / `Crc32::castagnoli()`: een incrementele rekenaar instantiëren, te gebruiken in combinatie met `update(chunk)`, `finalize()` en `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: de checksums van twee aangrenzende segmenten samenvoegen tot de checksum van de samengevoegde data

De broncode en tests staan in [crc](https://github.com/anydb-run/api/tree/main/crc).
