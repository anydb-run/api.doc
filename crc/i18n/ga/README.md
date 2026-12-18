# crc

Leabharlann seiceáil iomarcaigh chiorclach (CRC) curtha i gcrích go hiomlán in MoonBit, agus tacaíocht ag baint léi le spriocanna Native, Wasm-GC, Wasm agus JS.

Tá CRC16-XMODEM agus CRC16-CCITT-FALSE ionsuite inti, chomh maith le CRC32 agus CRC32C a bhfuil optamaithe cuardaigh tábla comhthráith ag baint leo; soláthraítear ríomhaire srutha méadaitheach agus comhéadan chun maitríseanna GF(2) a chomhcheangal.

## Samplaí úsáide

Tairg é isteach i `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Ríomh uair amháin nó ríomh méadaitheach i mblúirí agus comhcheangail seiceálacha:

```moonbit
// Ríomh CRC16-XMODEM, CRC32 agus CRC32C uair amháin
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Athshocraigh agus athúsáid tar éis ríomh méadaitheach i mblúirí
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Comhcheangail seiceálacha dhá chuid sonraí gan an bunshonraí a bheith ag teastáil
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algartaim agus gnéithe

- Glacann gach comhéadan `BytesView`; ní gá cóipeáil chun scagairtí a léamh
- Úsáideann CRC32 agus CRC32C príomhchiorcal a bhaineann úsáid as cuardach tábla scoilte, agus déanann siad níos mó ná baite amháin a phróiseáil in gach iarmhairt chun toradh sonraí móra a fheabhsú
- Tá `crc32_combine` agus `crc32c_combine` bunaithe ar chumhachtú tapa maitríseanna GF(2), agus comhcheanglaíonn siad seiceálacha blúirí in am logartamach

## Míniúcháin ar na comhéadain

### Seiceálacha shé shuaimhne

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: Ríomh CRC16-XMODEM uair amháin ar scagart byte nó ar shreang ASCII íon (is é nialas iomlán an luach tosaigh; oiriúnach do hashanna sliotán comhla)
- `crc16_ccitt(data)`: Ríomh CRC16-CCITT-FALSE uair amháin
- `Crc16::xmodem()` / `Crc16::ccitt()`: Cruthaigh ríomhaire méadaitheach agus úsáid é in éineacht le `update(chunk)`, `finalize()`, `reset()`

### Seiceálacha tríocha agus dhá shuaimhne

- `crc32(data)` / `crc32c(data)`: Ríomh seiceálacha IEEE 802.3 agus Castagnoli uair amháin
- `Crc32::ieee()` / `Crc32::castagnoli()`: Cruthaigh ríomhaire méadaitheach agus úsáid é in éineacht le `update(chunk)`, `finalize()`, `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: Comhcheangail seiceálacha dhá chuid chomhleanúnacha chun seiceáil na sonraí comhcheangailte a fháil

Feictear an cód foinse agus na tástálacha in [crc](https://github.com/anydb-run/api/tree/main/crc).
