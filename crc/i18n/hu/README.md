# crc

Tiszta MoonBitben megvalósított ciklikus redundanciaellenőrző könyvtár, amely a Native, Wasm-GC, Wasm és JS célokat egyaránt támogatja.

Beépített CRC16-XMODEM, CRC16-CCITT-FALSE, valamint párhuzamos táblázatkereséssel optimalizált CRC32 és CRC32C, továbbá inkrementális, folyamatos számológép és GF(2) mátrix-egyesítő interfész.

## Használati példa

Bevonása a `moon.pkg` fájlban:

```moonbit
import {
  "anydb/api/crc",
}
```

Egyszeri számítás, illetve blokkonkénti inkrementális számítás és ellenőrzőösszegek egyesítése:

```moonbit
// CRC16-XMODEM, CRC32 és CRC32C egyszeri kiszámítása
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Blokkonkénti inkrementális számítás után visszaállítás és újrafelhasználás
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Az eredeti adat nélkül is egyesíthető a két adatszegmens ellenőrzőösszege
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritmusok és jellemzők

- Valamennyi interfész `BytesView`-t fogad, a részenkénti olvasás másolás nélkül történik
- A CRC32 és a CRC32C szeletelt táblázatkeresést használó fő ciklust alkalmaz, minden iterációban egyszerre több bájtot dolgoz fel a nagy adattömegek átviteli sebességének növelése érdekében
- A `crc32_combine` és a `crc32c_combine` a GF(2) mátrix gyors hatványozásán alapul, logaritmikus időben egyesíti a szegmensek ellenőrzőösszegét

## Interfészleírás

### 16 bites ellenőrzés

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: bájtszelet vagy tisztán ASCII karakterlánc CRC16-XMODEM értékének egyszeri kiszámítása (a kezdőérték csupa nulla, klaszterhely-hasheléshez alkalmas)
- `crc16_ccitt(data)`: a CRC16-CCITT-FALSE egyszeri kiszámítása
- `Crc16::xmodem()` / `Crc16::ccitt()`: inkrementális számológép létrehozása, amely az `update(chunk)`, `finalize()`, `reset()` metódusokkal használható

### 32 bites ellenőrzés

- `crc32(data)` / `crc32c(data)`: az IEEE 802.3 és a Castagnoli ellenőrzőösszeg egyszeri kiszámítása
- `Crc32::ieee()` / `Crc32::castagnoli()`: inkrementális számológép létrehozása, amely az `update(chunk)`, `finalize()`, `reset()` metódusokkal használható
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: két szomszédos szegmens ellenőrzőösszegének egyesítése az összefűzött adat ellenőrzőösszegévé

A forráskód és a tesztek itt találhatók: [crc](https://github.com/anydb-run/api/tree/main/crc).
