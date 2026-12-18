# crc

Isang library para sa cyclic redundancy check na purong ipinatupad sa MoonBit, na sumusuporta rin sa mga target na Native, Wasm-GC, Wasm, at JS.

May kasamang CRC16-XMODEM, CRC16-CCITT-FALSE, pati na rin ang CRC32 at CRC32C na in-optimize gamit ang parallel table lookup, at nagbibigay din ng incremental streaming calculator at GF(2) matrix-merging interface.

## Halimbawa ng paggamit

Idagdag sa `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Isang beses na pagkalkula o chunked incremental na pagkalkula at pagsasama-sama ng checksum:

```moonbit
// Isang beses na kalkulahin ang CRC16-XMODEM, CRC32, at CRC32C
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Pagkatapos ng chunked incremental na pagkalkula, i-reset at gamitin muli
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Pagsamahin ang checksum ng dalawang data segment nang hindi kailangan ang orihinal na data
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Mga algorithm at feature

- Ang lahat ng interface ay tumatanggap ng `BytesView`, kaya hindi kailangan ng copy para sa pagbabasa nang pa-segment
- Ang CRC32 at CRC32C ay gumagamit ng slice-based table lookup sa pangunahing loop, at nagpoproseso ng maraming byte sa bawat iteration para mapataas ang throughput sa malalaking data
- Ang `crc32_combine` at `crc32c_combine` ay nakabase sa mabilis na power ng GF(2) matrix, at pinagsasama ang mga segment checksum sa logarithmic time

## Mga paliwanag sa interface

### 16-bit na checksum

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: Isang beses na kinakalkula ang CRC16-XMODEM para sa isang byte slice o purong ASCII string (ang initial value ay puro zero, at angkop ito para sa cluster-slot hashing)
- `crc16_ccitt(data)`: Isang beses na kinakalkula ang CRC16-CCITT-FALSE
- `Crc16::xmodem()` / `Crc16::ccitt()`: Gumagawa ng incremental calculator na ginagamit kasama ng `update(chunk)`, `finalize()`, at `reset()`

### 32-bit na checksum

- `crc32(data)` / `crc32c(data)`: Isang beses na kinakalkula ang IEEE 802.3 at Castagnoli checksum
- `Crc32::ieee()` / `Crc32::castagnoli()`: Gumagawa ng incremental calculator na ginagamit kasama ng `update(chunk)`, `finalize()`, at `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: Pinagsasama ang dalawang magkatabing checksum para maging checksum ng pinagdugtong na data

Ang source code at mga test ay makikita sa [crc](https://github.com/anydb-run/api/tree/main/crc).
