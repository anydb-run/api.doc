# crc

Ett CRC-bibliotek helt implementerat i MoonBit, som stöder målen Native, Wasm-GC, Wasm och JS.

Inbyggt stöd för CRC16-XMODEM och CRC16-CCITT-FALSE, samt CRC32 och CRC32C med parallell tabellsökningsoptimering, och tillhandahåller en inkrementell strömbaserad beräknare samt ett GF(2)-matris-sammanslagningsgränssnitt.

## Användningsexempel

Importera i `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Beräkna allt på en gång eller utför inkrementell blockvis beräkning och slå samman kontrollsummor:

```moonbit
// Beräkna CRC16-XMODEM, CRC32 och CRC32C på en gång
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Återställ och återanvänd efter inkrementell blockvis beräkning
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Slå samman kontrollsummor för två datasegment utan att behöva originaldatan
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritmer och funktioner

- Alla gränssnitt tar emot `BytesView`, delad läsning sker utan kopiering
- CRC32 och CRC32C använder en huvudloop med tabellsökning på segment, varje iteration bearbetar flera bytes samtidigt för att öka genomströmningen för stora datamängder
- `crc32_combine` och `crc32c_combine` baseras på snabb potensberäkning med GF(2)-matriser och slår samman segmenterade kontrollsummor inom logaritmisk tid

## Gränssnittsbeskrivning

### Sextonbitarskontrollsummor

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: Beräknar CRC16-XMODEM på en byte-sekvens eller en ren ASCII-sträng på en gång (initialvärdet är nollor, lämpligt för hashning av klusterplatser)
- `crc16_ccitt(data)`: Beräknar CRC16-CCITT-FALSE på en gång
- `Crc16::xmodem()` / `Crc16::ccitt()`: Skapar en inkrementell beräknare som används tillsammans med `update(chunk)`, `finalize()` och `reset()`

### Trettiotvåbitarskontrollsummor

- `crc32(data)` / `crc32c(data)`: Beräknar IEEE 802.3- respektive Castagnoli-kontrollsumman på en gång
- `Crc32::ieee()` / `Crc32::castagnoli()`: Skapar en inkrementell beräknare som används tillsammans med `update(chunk)`, `finalize()` och `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: Slår samman kontrollsummor för två intilliggande segment till kontrollsumman för den sammanfogade datan

Källkod och tester finns i [crc](https://github.com/anydb-run/api/tree/main/crc).
