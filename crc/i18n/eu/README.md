# crc

MoonBit hutsean gauzatutako birrepikagarritasun egiaztapen (CRC) liburutegia; Native, Wasm-GC, Wasm eta JS helburuekin funtzionatzen du.

CRC16-XMODEM eta CRC16-CCITT-FALSE barneratuak ditu, baita taula-bilaketa paraleloarekin optimizatutako CRC32 eta CRC32C ere; halaber, kalkulagailu inkrementaleko fluxuak eta GF(2) matrizeen konbinatze-interfazeak eskaintzen ditu.

## Erabilera-adibideak

`moon.pkg` fitxategian importatu:

```moonbit
import {
  "anydb/api/crc",
}
```

Behin-kalkulua edo bloke-tarte inkrementaleko kalkulua eta egiaztapen-konbinazioa:

```moonbit
// Kalkulatu behin CRC16-XMODEM, CRC32 eta CRC32C
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Blokeetan inkrementalki kalkulatu ondoren, berrabiarazi eta berrerabili
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Jatorrizko datuak behar gabe, bi datu-segmenturen egiaztapenak konbina
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritmoak eta ezaugarriak

- Interfaze guztiek `BytesView` onartzen dute; zatika irakurtzeak ez du kopiorik behar
- CRC32 eta CRC32C algoritmoek taula-bilaketa zati-dun ziklo nagusiak erabiltzen dituzte; iterazio bakoitzean byte anitz prozesatzen dituzte, datu-bloke handien zama-ahalmena handitzeko
- `crc32_combine` eta `crc32c_combine` funtzioek GF(2) matrizeen potentzia azkarren bidezko metodoa erabiltzen dute, segmentuen egiaztapenak logaritmo-denboran konbinatzeko

## Interfazeen deskribapena

### 16 biteko egiaztapenak

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: byte-segmentu baten edo ASCII hutseko kate baten CRC16-XMODEM behin kalkulatzen du (hasierako balioa zero guztizkoa da; klusterreko atalen hasheatzeko egokia)
- `crc16_ccitt(data)`: CRC16-CCITT-FALSE behin kalkulatzen du
- `Crc16::xmodem()` / `Crc16::ccitt()`: kalkulagailu inkrementalak sortzen dituzte; `update(chunk)`, `finalize()` eta `reset()` metodoekin erabili behar dira

### 32 biteko egiaztapenak

- `crc32(data)` / `crc32c(data)`: IEEE 802.3 eta Castagnoli egiaztapenak behin kalkulatzen dituzte
- `Crc32::ieee()` / `Crc32::castagnoli()`: kalkulagailu inkrementalak sortzen dituzte; `update(chunk)`, `finalize()` eta `reset()` metodoekin erabili behar dira
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: elkarren ondoko bi egiaztapen konbinatzen ditu, datuak elkartutako egiaztapen bakarra lortzeko

Iturri-kodea eta probak [crc](https://github.com/anydb-run/api/tree/main/crc) direktorioan daude.
