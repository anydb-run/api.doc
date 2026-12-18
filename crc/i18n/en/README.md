# crc

A cyclic redundancy check library implemented purely in MoonBit, supporting Native, Wasm-GC, Wasm, and JS targets.

Ships with CRC16-XMODEM and CRC16-CCITT-FALSE, plus parallel lookup-table-optimized CRC32 and CRC32C, along with an incremental streaming calculator and a GF(2) matrix merge interface.

## Usage Example

Import in `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

One-shot calculation or chunked incremental calculation with checksum merging:

```moonbit
// One-shot CRC16-XMODEM, CRC32, and CRC32C calculation
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Chunked incremental calculation with reset for reuse
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Merge the checksums of two data segments without the original data
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algorithms & Features

- All interfaces accept `BytesView`; slice reads require no copy
- CRC32 and CRC32C use a sliced lookup-table main loop, processing multiple bytes per iteration to boost throughput on large data blocks
- `crc32_combine` and `crc32c_combine` leverage GF(2) matrix fast exponentiation to merge segmented checksums in logarithmic time

## API Reference

### 16-bit Checksums

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: one-shot computation of CRC16-XMODEM for a byte slice or plain ASCII string (zero initial value, suitable for cluster slot hashing)
- `crc16_ccitt(data)`: One-shot CRC16-CCITT-FALSE calculation
- `Crc16::xmodem()` / `Crc16::ccitt()`: Constructs an incremental calculator to use with `update(chunk)`, `finalize()`, and `reset()`

### 32-bit Checksums

- `crc32(data)` / `crc32c(data)`: One-shot IEEE 802.3 and Castagnoli checksum calculation
- `Crc32::ieee()` / `Crc32::castagnoli()`: Constructs an incremental calculator to use with `update(chunk)`, `finalize()`, and `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: Merge two adjacent segment checksums into the checksum of the concatenated data

Source code and tests: [crc](https://github.com/anydb-run/api/tree/main/crc).
