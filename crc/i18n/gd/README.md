# crc

Leabharlann dearbhaidh chòrrachais cearcallach air a cur an gnìomh ann am MoonBit a-mhàin, a' toirt taic do na chinn-uidhe Native, Wasm-GC, Wasm agus JS.

Tha CRC16-XMODEM agus CRC16-CCITT-FALSE air an togail a-steach, a bharrachd air CRC32 agus CRC32C air an leasachadh le clàran-rannsachaidh co-shìnte; tha àireamhaiche sruthach mean-fhàsach agus eadar-aghaidh airson co-aonadh maitris GF(2) rim faighinn cuideachd.

## Eisimpleir cleachdaidh

Cuir a-steach ann am `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Àireamhachadh aon-ghluasaid no àireamhachadh mean-fhàsach le bhlocaichean agus co-aonadh nan beachdan-dèanaidh:

```moonbit
// Àireamhachadh aon-ghluasaid de CRC16-XMODEM, CRC32 agus CRC32C
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Ath-shuidheachadh agus ath-chleachdadh às dèidh àireamhachadh mean-fhàsach le bhlocaichean
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Co-aonadh beachdan-dèanaidh dà shliotan dàta gun an tùs-dàta a bhith agad
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritmean agus feartan

- Tha na h-eadar-aghaidhean uile a' gabhail ri `BytesView`, agus chan eil feum air leth-bhreacan nuair a thèid dàta a leughadh ann am pìosan
- Tha CRC32 agus CRC32C a' cleachdadh lùb phrìomhail stèidhichte air clàran-rannsachaidh air an gearradh, a' giullachd iomadh bait gach turas gus toradh dàta mhòir a mheudachadh
- Tha `crc32_combine` agus `crc32c_combine` stèidhichte air cumhachd luath maitris GF(2), agus co-aonaichidh iad beachdan-dèanaidh pìosail ann an ùine logaritmeach

## Mìneachadh eadar-aghaidh

### Beachd-dèanaidh sia-deug-bit

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: CRC16-XMODEM a chunntadh aon-ghluasaid airson sliotan bait no sreathan ASCII glan (luach tùsail làn-neoni, freagarrach airson hasaichean shliotan clustair)
- `crc16_ccitt(data)`: CRC16-CCITT-FALSE a chunntadh aon-ghluasaid
- `Crc16::xmodem()` / `Crc16::ccitt()`: àireamhaiche mean-fhàsach a chruthachadh airson cleachdadh le `update(chunk)`, `finalize()` agus `reset()`

### Beachd-dèanaidh trì fichead-bit

- `crc32(data)` / `crc32c(data)`: beachdan-dèanaidh IEEE 802.3 agus Castagnoli a chunntadh aon-ghluasaid
- `Crc32::ieee()` / `Crc32::castagnoli()`: àireamhaiche mean-fhàsach a chruthachadh airson cleachdadh le `update(chunk)`, `finalize()` agus `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: beachdan-dèanaidh dà shliotan ri taobh a chèile a chur ri chèile gu beachd-dèanaidh an dàta co-cheangailte

Faicear an còd-tùs agus na deuchainnean aig [crc](https://github.com/anydb-run/api/tree/main/crc).
