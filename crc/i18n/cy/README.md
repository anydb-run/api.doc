# crc

Llyfrgell gwiriad gwrthgyfrif cylchredol a gyflawnir yn unig mewn MoonBit, sy'n cefnodi nodweddion Native, Wasm-GC, Wasm a JS ar yr un pryd.

Mae'n cynnwys CRC16-XMODEM a CRC16-CCITT-FALSE, ynghyd â CRC32 a CRC32C wedi eu hoptimeiddio gyda thablau paralel, ac mae'n darparu cyfrifiwr llif cynyddol a rhyngwyneb uno matricsau GF(2).

## Enghreifftiau o ddefnydd

Cyflwynwch yn `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Cyfrifwch unwaith neu gyfrifwch yn gynyddol mewn blociau ac uno'r swm gwiriad:

```moonbit
// Cyfrifwch CRC16-XMODEM, CRC32 a CRC32C unwaith
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Ailsefydlo a defnyddio eto ar ôl cyfrifo'n gynyddol mewn blociau
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Uno swm gwiriad dau ddarn o ddata heb angen y data gwreiddiol
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algorithmau a nodweddion

- Mae pob rhyngwyneb yn derbyn `BytesView`, felly nid oes angen copïo wrth ddarllen mewn darnau
- Mae CRC32 a CRC32C yn defnyddio cylch prifol tablau torri, gan brosesu nifer o feintiau bob iteriad i wella trosglwyddo data mawr
- Mae `crc32_combine` a `crc32c_combine` yn seiliedig ar bŵer cyflym matricsau GF(2), gan uno swm gwiriad rhanbarthol mewn amser logaritmig

## Esboniad o'r rhyngwynebau

### Gwiriad 16-bit

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: Cyfrifwch CRC16-XMODEM unwaith ar gyfer darn baid neu ddynodlen ASCII pur (gwerth cychwynnol yw sero llawn, yn addas ar gyfer hashio slotiau clwstwr)
- `crc16_ccitt(data)`: Cyfrifwch CRC16-CCITT-FALSE unwaith
- `Crc16::xmodem()` / `Crc16::ccitt()`: Creu cyfrifiwr cynyddol, a ddefnyddir gyda `update(chunk)`, `finalize()` a `reset()`

### Gwiriad 32-bit

- `crc32(data)` / `crc32c(data)`: Cyfrifwch swm gwiriad IEEE 802.3 a Castagnoli unwaith
- `Crc32::ieee()` / `Crc32::castagnoli()`: Creu cyfrifiwr cynyddol, a ddefnyddir gyda `update(chunk)`, `finalize()` a `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: Uno swm gwiriad dau ddarn cyfagos i gael swm gwiriad y data cymhlyg

Gweler y cod ffynhonnell a'r profion yn [crc](https://github.com/anydb-run/api/tree/main/crc).
