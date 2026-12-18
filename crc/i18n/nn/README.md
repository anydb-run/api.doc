# crc

Ein CRC-bibliotek implementert reint i MoonBit, med støtte for måla Native, Wasm-GC, Wasm og JS.

Innebygd CRC16-XMODEM og CRC16-CCITT-FALSE, samt parallelle tabelløkt-optimerte CRC32 og CRC32C, med inkrementelle strømkalkulatorar og GF(2)-matrisemergingrensesnitt.

## Bruksempel

Inkluder i `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Berekn sjekksummen på éin gong, eller del dataa i blokker, berekn inkrementelt og slå saman:

```moonbit
// Berekn CRC16-XMODEM, CRC32 og CRC32C på éin gong
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Nullstill og gjenbruk etter inkrementell blokkberekning
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Slå saman sjekksummane for to datapartar utan originaldataa
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritmar og eigenskapar

- Alle grensesnitt tek imot `BytesView`; delvis lesing krev ikkje kopiering
- CRC32 og CRC32C nyttar hovudsløyfer med skivedtabell, og handsamar fleire byte per iterasjon for å auke gjennomstrøyminga av store datablokkar
- `crc32_combine` og `crc32c_combine` er baserte på rask potensutrekning med GF(2)-matriser og slår saman delsjekksummar i logaritmisk tid

## Grensesnittspesifikasjon

### Sekstenbitars sjekksummar

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: Berekn CRC16-XMODEM for eit byteutdrag eller ei rein ASCII-streng på éin gong (startverdi alle nullar, eigna for hasj i klynjeplassar)
- `crc16_ccitt(data)`: Berekn CRC16-CCITT-FALSE på éin gong
- `Crc16::xmodem()` / `Crc16::ccitt()`: Opprett ein inkrementell kalkulator til bruk saman med `update(chunk)`, `finalize()`, `reset()`

### Trettiotvåbitars sjekksummar

- `crc32(data)` / `crc32c(data)`: Berekn IEEE 802.3- og Castagnoli-sjekksummar på éin gong
- `Crc32::ieee()` / `Crc32::castagnoli()`: Opprett ein inkrementell kalkulator til bruk saman med `update(chunk)`, `finalize()`, `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: Slå saman sjekksummane for to tilstøytande datapartar til sjekksuma for dei samanslåtte dataa

Kjelkode og testar finnast i [crc](https://github.com/anydb-run/api/tree/main/crc).
