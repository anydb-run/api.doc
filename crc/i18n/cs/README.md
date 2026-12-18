# crc

Knihovna pro kontrolu redundance (CRC) implementovaná čistě v MoonBitu, podporující cíle Native, Wasm-GC, Wasm i JS.

Obsahuje CRC16-XMODEM, CRC16-CCITT-FALSE, optimalizované paralelní tabulkové výpočty CRC32 a CRC32C, inkrementální proudové kalkulátory i rozhraní pro slučování matic GF(2).

## Příklady použití

Do `moon.pkg` importujte:

```moonbit
import {
  "anydb/api/crc",
}
```

Jednorázový výpočet nebo inkrementální výpočet po blocích s následným slučováním kontrolních součtů:

```moonbit
// Jednorázový výpočet CRC16-XMODEM, CRC32 a CRC32C
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Po inkrementálním výpočtu po blocích lze kalkulátor resetovat a znovu použít
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Kontrolní součty dvou datových segmentů lze sloučit bez potřeby původního textu
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritmy a vlastnosti

- Všechna rozhraní přijímají `BytesView`, při čtení po segmentech není třeba kopírovat data
- CRC32 a CRC32C používají hlavní cyklus s tabulkovým vyhledáváním po segmentech, který v každé iteraci zpracuje více bajtů a tím zvyšuje propustnost při zpracování velkých datových bloků
- `crc32_combine` a `crc32c_combine` využívají rychlou exponentiaci matic GF(2) a slučují kontrolní součty segmentů v logaritmickém čase

## Popis rozhraní

### Šestnáctibitové kontrolní součty

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: jednorázově vypočítá CRC16-XMODEM pro řez bajtů nebo čistě ASCII řetězec (počáteční hodnota je nulová, vhodná pro hashe slotů clusteru)
- `crc16_ccitt(data)`: jednorázově vypočítá CRC16-CCITT-FALSE
- `Crc16::xmodem()` / `Crc16::ccitt()`: vytvoří inkrementální kalkulátor určený k použití s metodami `update(chunk)`, `finalize()` a `reset()`

### Třicetdva bitové kontrolní součty

- `crc32(data)` / `crc32c(data)`: jednorázově vypočítá kontrolní součty IEEE 802.3 a Castagnoliho
- `Crc32::ieee()` / `Crc32::castagnoli()`: vytvoří inkrementální kalkulátor určený k použití s metodami `update(chunk)`, `finalize()` a `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: sloučí kontrolní součty dvou sousedních segmentů do kontrolního součtu jejich spojení

Zdrojový kód a testy najdete v [crc](https://github.com/anydb-run/api/tree/main/crc).
