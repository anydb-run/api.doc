# crc

Puhtalt MoonBitis rakendatud tsüklilise üleliigsuse kontrolli (CRC) raamatukogu, mis toetab sihtmärke Native, Wasm-GC, Wasm ja JS.

Sisemine CRC16-XMODEM, CRC16-CCITT-FALSE ning paralleelse tabeliotsingu abil optimeeritud CRC32 ja CRC32C; lisaks pakutakse järkjärgulist voogarvutit ja GF(2) maatriksite ühendamise liidest.

## Kasutusnäide

Lisa faili `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Ühekordne arvutus või tükiti järkjärguline arvutus ja kontrollsummade ühendamine:

```moonbit
// Arvuta ühekordselt CRC16-XMODEM, CRC32 ja CRC32C
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Taaskasuta pärast tükiti järkjärgulist arvutust lähtestamisega
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Ühenda kahe andmepala kontrollsummad ilma algsete andmeteta
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritmid ja omadused

- Kõik liidesed võtavad vastu `BytesView`, seega pole fragmentide lugemiseks kopeerimist vaja
- CRC32 ja CRC32C kasutavad lõigatud tabeliotsinguga põhitsüklit, mis töötleb igas iteratsioonis korraga mitu baiti, suurendades suurte andmemahtude läbilaskevõimet
- `crc32_combine` ja `crc32c_combine` põhinevad GF(2) maatriksi kiirel potentsimisel ning ühendavad segmentide kontrollsummad logaritmilises ajas

## Liidese kirjeldus

### 16-bitine kontrollsumma

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: arvuta ühekordselt baitide lõigu või puhta ASCII-ahela CRC16-XMODEM (algväärtus on nullid, sobib klasterpesade hashingiks)
- `crc16_ccitt(data)`: arvuta ühekordselt CRC16-CCITT-FALSE
- `Crc16::xmodem()` / `Crc16::ccitt()`: loo järkjärguline arvuti, mida kasutatakse koos meetoditega `update(chunk)`, `finalize()`, `reset()`

### 32-bitine kontrollsumma

- `crc32(data)` / `crc32c(data)`: arvuta ühekordselt IEEE 802.3 ja Castagnoli kontrollsummad
- `Crc32::ieee()` / `Crc32::castagnoli()`: loo järkjärguline arvuti, mida kasutatakse koos meetoditega `update(chunk)`, `finalize()`, `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: ühenda kõrvuti asetsevad kontrollsummad üheks ühendatud andmete kontrollsummaks

Lähtekood ja testid leiate aadressilt [crc](https://github.com/anydb-run/api/tree/main/crc).
