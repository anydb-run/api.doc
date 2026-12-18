# crc

Pirtûkek Kontrola Zêdehiya Çerxî (CRC) ku bi temamî bi MoonBit hatiye pêkanîn; di heman demê de armancên Native, Wasm-GC, Wasm û JS piştgirî dike.

Di hundirê de CRC16-XMODEM, CRC16-CCITT-FALSE, herwiha CRC32 û CRC32C yên bi optimîzasyona tabloya paralel dihewîne; hesabkerên zêdekirî yên herikî û navrûyên yekkirina matrîsên GF(2) jî pêşkêş dike.

## Mînakên bikaranînê

Di `moon.pkg` de bide nav:

```moonbit
import {
  "anydb/api/crc",
}
```

Hesabkirina yekcarî an jî hesabkirina herikî ya perçeperçe û yekkirina kolanên kontrolê:

```moonbit
// Hesabkirina yekcarî ya CRC16-XMODEM, CRC32 û CRC32C
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Piştî hesabkirina perçeperçeyê, ji nû ve destpêkirin û ji nû ve bikaranîn
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Bêyî daneyên orîjînal, kolanên kontrolê yên du parçeyan bi hev re dike
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algorîtm û taybetmendî

- Hemû navrû `BytesView` qebûl dikin; xwendina perçeyan bêyî kopîkirinê pêkan e
- CRC32 û CRC32C bi çerxa sereke ya tabloya perçeyan dixebitin; di her dubarekirinê de gelek byte bi hev re derdixin da ku derbasbariya daneyên mezin bilind bikin
- `crc32_combine` û `crc32c_combine` li ser hêza bilez a matrîsên GF(2) ava bûne û di dema logarîtmî de kolanên kontrolê yên perçeyan bi hev re dikin

## Şîroveya navrûyan

### Kontrola dehûshêst bitî

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: CRC16-XMODEM a perçeya byteyan an jî rêzika tenê-ASCII-yê bi yekcarî hesab dike (nirxa destpêkê hemû sifir e; ji bo heşîrkirina slotên komê guncaw e)
- `crc16_ccitt(data)`: CRC16-CCITT-FALSE bi yekcarî hesab dike
- `Crc16::xmodem()` / `Crc16::ccitt()`: hesabkerên zêdekirî ava dikin; bi `update(chunk)`, `finalize()` û `reset()` re têne bikaranîn

### Kontrola sêûdûyêst bitî

- `crc32(data)` / `crc32c(data)`: kolanên kontrolê yên IEEE 802.3 û Castagnoli bi yekcarî hesab dikin
- `Crc32::ieee()` / `Crc32::castagnoli()`: hesabkerên zêdekirî ava dikin; bi `update(chunk)`, `finalize()` û `reset()` re têne bikaranîn
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: kolanên kontrolê yên du parçeyên cîran bi hev re dikin da ku kolanê kontrolê yê daneyên peçandî bidin

Koda çavkanî û ceribandin li [crc](https://github.com/anydb-run/api/tree/main/crc).
