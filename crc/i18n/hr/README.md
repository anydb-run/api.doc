# crc

Knjižnica za provjeru redundancije (CRC) implementirana isključivo u MoonBitu, koja podržava ciljeve Native, Wasm-GC, Wasm i JS.

Ugrađeni su CRC16-XMODEM i CRC16-CCITT-FALSE te CRC32 i CRC32C optimizirani paralelnim pretraživanjem tablica, uz dostupne inkrementalne računare za tokove i sučelje za spajanje GF(2) matrica.

## Primjer upotrebe

Uvesti u `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Jednokratno izračunavanje ili inkrementalno izračunavanje po dijelovima s spajanjem kontrolnih zbrojeva:

```moonbit
// Jednokratno izračunavanje CRC16-XMODEM-a, CRC32-a i CRC32C-a
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Ponovna uporaba nakon resetiranja inkrementalnog izračunavanja po dijelovima
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Spajanje kontrolnih zbrojeva dvaju podataka bez potrebe za izvornim podacima
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritmi i značajke

- Sva sučelja prihvaćaju `BytesView`, pa fragmentirano čitanje ne zahtijeva kopiranje
- CRC32 i CRC32C koriste glavnu petlju s pretraživanjem tablica po segmentima; svaka iteracija istodobno obrađuje više bajtova kako bi se povećala propusnost pri obradi velikih količina podataka
- `crc32_combine` i `crc32c_combine` temelje se na brzom potenciranju GF(2) matrica te u logaritamskom vremenu spajaju kontrolne zbrojeve segmenata

## Opis sučelja

### Šesnaestobitna provjera

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: jednokratno izračunava CRC16-XMODEM za presjek bajtova ili čisti ASCII niz (početna vrijednost sastoji se isključivo od nula, prikladno za heširanje utora klastera)
- `crc16_ccitt(data)`: jednokratno izračunava CRC16-CCITT-FALSE
- `Crc16::xmodem()` / `Crc16::ccitt()`: konstruira inkrementalni računar koji se upotrebljava uz `update(chunk)`, `finalize()` i `reset()`

### Tridesetdvobitna provjera

- `crc32(data)` / `crc32c(data)`: jednokratno izračunava kontrolne zbrojeve po IEEE 802.3 i Castagnolijevu
- `Crc32::ieee()` / `Crc32::castagnoli()`: konstruira inkrementalni računar koji se upotrebljava uz `update(chunk)`, `finalize()` i `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: spaja susjedna kontrolna zbroja u kontrolni zbroj spojenih podataka

Izvorni kod i testovi dostupni su u [crc](https://github.com/anydb-run/api/tree/main/crc).
