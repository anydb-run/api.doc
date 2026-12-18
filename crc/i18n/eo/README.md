# crc

Biblioteko de cikla redundanca kontrolo, tute realigita per MoonBit; samtempe subtenas la celplatformojn Native, Wasm-GC, Wasm kaj JS.

Enkonstruitaj CRC16-XMODEM, CRC16-CCITT-FALSE, kaj paralele tabelserĉe optimumigitaj CRC32 kaj CRC32C; provizas ankaŭ inkrementajn fluajn kalkulilojn kaj GF(2)-matricajn kunfandajn interfacojn.

## Ekzemploj de uzo

Enkonduku en `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Unufoja kalkulo aŭ inkrementa kalkulo laŭ blokoj kaj kunfando de kontrolsumoj:

```moonbit
// Unufoje kalkulu CRC16-XMODEM, CRC32 kaj CRC32C
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Post inkrementa kalkulo laŭ blokoj, restarigu kaj reuzu
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Kunfandu la kontrolsumojn de du datumpecoj sen bezono de la originalaj datumoj
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritmoj kaj funkcioj

- Ĉiuj interfacoj akceptas `BytesView`; fragmenta legado ne postulas kopiadon
- CRC32 kaj CRC32C uzas ĉefajn ciklojn kun tabelserĉo laŭ bajtajn tranĉaĵojn; ĉiu iteracio samtempe prilaboras plurajn bajtojn por plialtigi la tragaĵkapablon de grandaj datumkvantoj
- `crc32_combine` kaj `crc32c_combine` baziĝas sur rapida potencado de GF(2)-matricoj por kunfandi segmentajn kontrolsumojn en logaritma tempo

## Interfaca priskribo

### Deksesbitaj kontrolsumoj

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: unufoje kalkulu CRC16-XMODEM por bajta tranĉaĵo aŭ tute ASCII-a ĉeno (la komenca valoro estas nuloj; taŭge por hasado de klustraj fendoj)
- `crc16_ccitt(data)`: unufoje kalkulu CRC16-CCITT-FALSE
- `Crc16::xmodem()` / `Crc16::ccitt()`: konstruu inkrementan kalkulilon por uzi kun `update(chunk)`, `finalize()`, `reset()`

### Tridekdu-bitaj kontrolsumoj

- `crc32(data)` / `crc32c(data)`: unufoje kalkulu la kontrolsumojn IEEE 802.3 kaj Castagnoli
- `Crc32::ieee()` / `Crc32::castagnoli()`: konstruu inkrementan kalkulilon por uzi kun `update(chunk)`, `finalize()`, `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: kunfandu la kontrolsumojn de du apudaj datumpecoj en la kontrolsumon de la kunmetitaj datumoj

La fontkodo kaj testoj troviĝas ĉe [crc](https://github.com/anydb-run/api/tree/main/crc).
