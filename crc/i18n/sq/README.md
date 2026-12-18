# crc

Librari e kontrollit redundant ciklik, e implementuar plotësisht me MoonBit, që mbështet njëkohësisht objektivat Native, Wasm-GC, Wasm dhe JS.

Përmban CRC16-XMODEM, CRC16-CCITT-FALSE, si dhe CRC32 dhe CRC32C të optimizuara me tabela paralele, dhe ofron llogaritës shtesë me rrjedhë dhe ndërfaqe për bashkimin e matricave GF(2).

## Shembull përdorimi

Importojeni në `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Llogaritje njëherëshe ose llogaritje shtesë me blloqe dhe bashkim i checksum-eve:

```moonbit
// Llogaritje njëherëshe e CRC16-XMODEM, CRC32 dhe CRC32C
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Ripërdorim pas rivendosjes, pas llogaritjes shtesë me blloqe
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Bashkim i checksum-eve të dy segmenteve të të dhënave pa pasur nevojë për të dhënat origjinale
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritmet dhe veçoritë

- Të gjitha ndërfaqet pranojnë `BytesView`, ndaj leximi me fragmente nuk kërkon kopjim
- CRC32 dhe CRC32C përdorin një cikël kryesor me tabela segmentuare, duke përpunuar njëkohësisht disa bajte në çdo iteracion për të rritur prodhimtarinë me të dhëna të mëdha
- `crc32_combine` dhe `crc32c_combine` bazohen në fuqizimin e shpejtë të matricave GF(2) për të bashkuar checksum-et e segmenteve brenda kohës logaritmike

## Shpjegim i ndërfaqeve

### Kontroll 16-bitesh

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: llogarit njëherëshe CRC16-XMODEM për një segment bajtesh ose për një varg ASCII të pastër (vlera fillestare është zero; përshtatet për hashe të slot-eve të klasterit)
- `crc16_ccitt(data)`: llogarit njëherëshe CRC16-CCITT-FALSE
- `Crc16::xmodem()` / `Crc16::ccitt()`: krijojnë llogaritës shtesë që përdoren me `update(chunk)`, `finalize()`, `reset()`

### Kontroll 32-bitesh

- `crc32(data)` / `crc32c(data)`: llogarit njëherëshe checksum-et IEEE 802.3 dhe Castagnoli
- `Crc32::ieee()` / `Crc32::castagnoli()`: krijojnë llogaritës shtesë që përdoren me `update(chunk)`, `finalize()`, `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: bashkojnë checksum-et e dy segmenteve fqinje në checksum-in e të dhënave të bashkuara

Kodi burimor dhe testet gjenden te [crc](https://github.com/anydb-run/api/tree/main/crc).
