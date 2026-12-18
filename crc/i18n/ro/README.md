# crc

O bibliotecă de verificare redundantă ciclică implementată pur în MoonBit, care suportă simultan țintele Native, Wasm-GC, Wasm și JS.

Include CRC16-XMODEM, CRC16-CCITT-FALSE, precum și CRC32 și CRC32C optimizate prin tabele de căutare paralele, oferind totodată un calculator incremental pe flux și o interfață pentru combinarea matricelor GF(2).

## Exemplu de utilizare

Importați în `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Calculați o singură dată sau incremental pe blocuri, apoi combinați sumele de verificare:

```moonbit
// Calculează o singură dată CRC16-XMODEM, CRC32 și CRC32C
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Resetați și reutilizați după calculul incremental pe blocuri
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Combinați sumele de verificare ale două secțiuni de date fără a necesita datele originale
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritmi și caracteristici

- Toate interfețele acceptă `BytesView`, permițând citirea pe fragmente fără copiere.
- CRC32 și CRC32C folosesc o buclă principală bazată pe tabele de căutare segmentate, procesând simultan mai mulți octeți la fiecare iterație pentru a crește debitul la datele de volum mare.
- `crc32_combine` și `crc32c_combine` se bazează pe ridicarea rapidă la putere a matricelor GF(2) pentru a combina sumele de verificare segmentate într-un timp logaritmic.

## Descrierea interfețelor

### Verificare pe 16 biți

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: calculează o singură dată CRC16-XMODEM pentru o secvență de octeți sau pentru un șir pur ASCII (valoarea inițială este formată numai din zerouri, potrivită pentru hash-urile sloturilor de cluster).
- `crc16_ccitt(data)`: calculează o singură dată CRC16-CCITT-FALSE.
- `Crc16::xmodem()` / `Crc16::ccitt()`: construiesc un calculator incremental care se utilizează împreună cu `update(chunk)`, `finalize()` și `reset()`.

### Verificare pe 32 de biți

- `crc32(data)` / `crc32c(data)`: calculează o singură dată sumele de verificare IEEE 802.3 și, respectiv, Castagnoli.
- `Crc32::ieee()` / `Crc32::castagnoli()`: construiesc un calculator incremental care se utilizează împreună cu `update(chunk)`, `finalize()` și `reset()`.
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: combină sumele de verificare ale două secțiuni adiacente în suma de verificare a datelor concatenate.

Codul sursă și testele se găsesc la [crc](https://github.com/anydb-run/api/tree/main/crc).
