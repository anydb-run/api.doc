# crc

'n Sikliese oortolligheidskontrole-biblioteek wat volledig in MoonBit geïmplementeer is en Native, Wasm-GC, Wasm en JS-teikens ondersteun.

Ingaboud CRC16-XMODEM, CRC16-CCITT-FALSE, asook CRC32 en CRC32C met parallelle tabelle-opzoekingsoptimalisering; dit bied ook inkrementele stroomrekenaars en 'n GF(2)-matriessamesmeltingskoppelvlak.

## Gebruiksvoorbeelde

Voer in `moon.pkg` in:

```moonbit
import {
  "anydb/api/crc",
}
```

Bereken die kontrolesom eenmalig of inkrementeel in blokke en koppel hulle:

```moonbit
// Bereken CRC16-XMODEM, CRC32 en CRC32C eenmalig
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Hersien en hergebruik ná inkrementele blok-berekening
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Koppel die kontrolesomme van twee datastelle sonder die oorspronklike data
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritmes en kenmerke

- Alle koppelvlakke aanvaar `BytesView`; fragmentleeswerk vereis geen kopiëring nie
- CRC32 en CRC32C gebruik 'n hooflus met gesnyde tabelle-opsoeking; elke iterasie verwerk verskeie grepe gelykertydig om die devoer van groot datastelle te verbeter
- `crc32_combine` en `crc32c_combine` gebruik vinnige magsberekening met GF(2)-matrikse om segmentkontrolesomme binne logaritmiese tyd te koppel

## Koppelvlakbesonderhede

### Sestienbit-kontroles

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: Bereken CRC16-XMODEM eenmalig vir 'n greepsegment of 'n suiwer ASCII-string (die beginwaarde is alles nul; geskik vir klustersleutelhasjering)
- `crc16_ccitt(data)`: Bereken CRC16-CCITT-FALSE eenmalig
- `Crc16::xmodem()` / `Crc16::ccitt()`: Skep 'n inkrementele rekenaar wat saam met `update(chunk)`, `finalize()` en `reset()` gebruik word

### Twee-en-dertigbit-kontroles

- `crc32(data)` / `crc32c(data)`: Bereken IEEE 802.3- en Castagnoli-kontrolesomme eenmalig
- `Crc32::ieee()` / `Crc32::castagnoli()`: Skep 'n inkrementele rekenaar wat saam met `update(chunk)`, `finalize()` en `reset()` gebruik word
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: Koppel die kontrolesomme van twee aangrensende datastelle tot die kontrolesom van die saamgevoegde data

Die bronkode en toetse is beskikbaar by [crc](https://github.com/anydb-run/api/tree/main/crc).
