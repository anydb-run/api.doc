# crc

Hringóvirkniathugunarbókasafn sem er að fullu útfært í MoonBit og styður jafnframt Native, Wasm-GC, Wasm og JS sem markmið.

Innbyggt eru CRC16-XMODEM, CRC16-CCITT-FALSE, auk CRC32 og CRC32C með samhliða leitarborðsúttóun. Boðið er einnig fram aukin streymisreiknir og viðmót fyrir GF(2)-fylkisameiningu.

## Notkunardæmi

Innleiðið í `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Reiknið athugunarsömu í einu sinni eða í köflum með aukinni reikningu og sameinið hana:

```moonbit
// Reiknið CRC16-XMODEM, CRC32 og CRC32C í einu sinni
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Aukin köflaútreikningur, endurstilla og endurnýta
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Sameinið athugunarsummir tveggja gagnahluta án þess að hafa upprunagögnin
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Reiknir og eiginleikar

- Öll viðmót taka `BytesView`; lesa í köflum án afritunar
- CRC32 og CRC32C nota aðalhringrás með leitarborði fyrir skurðarköfla; hver ítrun vinnur marga baita samtímis til að auka umferð við stór gagnasöfn
- `crc32_combine` og `crc32c_combine` byggjast á hraðri veldisútreikningu GF(2)-fylkja og sameina athugunarsömir köfla á lógaritmískum tíma

## Viðmótsskýringar

### Sextán bita athugun

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: Reikna CRC16-XMODEM í einu sinni fyrir baitaskurð eða hreinn ASCII-streng (upphafsgildið er allt núll; hentugt fyrir klasterbasa-hása)
- `crc16_ccitt(data)`: Reikna CRC16-CCITT-FALSE í einu sinni
- `Crc16::xmodem()` / `Crc16::ccitt()`: Búið til aukinn reikni, notað í tengslum við `update(chunk)`, `finalize()` og `reset()`

### Þrjátíu og tveggja bita athugun

- `crc32(data)` / `crc32c(data)`: Reikna IEEE 802.3- og Castagnoli-athugunarsummur í einu sinni
- `Crc32::ieee()` / `Crc32::castagnoli()`: Búið til aukinn reikni, notað í tengslum við `update(chunk)`, `finalize()` og `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: Sameina athugunarsummir tveggja aðliggjandi hluta í athugunarsömu fyrir samtengdar gögn

Heimildarkóði og prófanir sjást í [crc](https://github.com/anydb-run/api/tree/main/crc).
