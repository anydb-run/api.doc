# crc

Kitabu cha ukaguzi wa mzunguko wa ziada kilichoandikwa kwa MoonBit pekee, kinachounga mkono malengo ya Native, Wasm-GC, Wasm na JS.

Kina CRC16-XMODEM na CRC16-CCITT-FALSE vilivyoundwa ndani, pamoja na CRC32 na CRC32C zilizoboreshwa kwa kutumia meza za utafutaji za sambamba; pia hutoa kalkulatori ya mtiririko wa ongezeko na kiolesura cha kuunganisha matriki za GF(2).

## Mfano wa matumizi

Ingiza katika `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Kokotoa mara moja au kwa vipande vya ongezeko na kuunganisha jumla za ukaguzi:

```moonbit
// Kokotoa CRC16-XMODEM, CRC32 na CRC32C mara moja
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Baada ya kukokotoa kwa vipande vya ongezeko, rejesha ili uweze kuitumia tena
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Unaweza kuunganisha jumla za ukaguzi za vipande viwili vya data bila kuhitaji data asili
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoriti na sifa

- Kiolesura zote zinakubali `BytesView`; kusoma kwa vipande hakuhitaji nakala
- CRC32 na CRC32C hutumia mizunguko ya msingi inayotumia meza za utafutaji iliyogawanywa katika vipande; kila mzunguko huchakata baadhi ya baiti ili kuongeza kasi ya data nyingi
- `crc32_combine` na `crc32c_combine` hutumia nguvu za haraka za matriki za GF(2) ili kuunganisha jumla za ukaguzi za vipande ndani ya muda wa logarithm

## Maelezo ya kiolesura

### Ukaguzi wa biti kumi na sita

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: kukokotoa CRC16-XMODEM mara moja kwa kipande cha baiti au mstari wa ASCII pekee (thamani ya awali ni sifuri zote, na inafaa kwa hashi za sehemu za kundi)
- `crc16_ccitt(data)`: kukokotoa CRC16-CCITT-FALSE mara moja
- `Crc16::xmodem()` / `Crc16::ccitt()`: kuunda kalkulatori ya ongezeko inayotumiwa pamoja na `update(chunk)`, `finalize()` na `reset()`

### Ukaguzi wa biti thelathini na mbili

- `crc32(data)` / `crc32c(data)`: kukokotoa jumla za ukaguzi za IEEE 802.3 na Castagnoli mara moja
- `Crc32::ieee()` / `Crc32::castagnoli()`: kuunda kalkulatori ya ongezeko inayotumiwa pamoja na `update(chunk)`, `finalize()` na `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: kuunganisha jumla za ukaguzi za vipande viwili vinavyofuatana kuwa jumla ya ukaguzi ya data iliyounganishwa

Msimbo chanzo na majaribio vipo katika [crc](https://github.com/anydb-run/api/tree/main/crc).
