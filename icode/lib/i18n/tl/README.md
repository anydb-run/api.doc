# icode/lib

Ang MoonBit ay isang pangunahing library para sa column-oriented na binary serialization at deserialization, na nakatutok sa dalawang target: Native (LLVM) at Wasm-GC.

Ang magkakaparehong field ay muling iniaayos at ini-compress ayon sa column, na nagbabalanse sa maliit na laki ng data at mataas na throughput, at nananatiling tugma sa little-endian wire protocol ng Rust version ng `icode`.

## Pagsusuri sa Performance

${ ./bench.md }

## Mga halimbawa ng pag-install at paggamit

Mag-install ng mga dependency at code generation tool：

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Sa `moon.pkg`, i-import ang runtime (ang `#icode.*` ay kabilang sa external tool attribute namespace ng MoonBit, zero compiler warnings)：

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Magdagdag ng markang `#icode._` sa isang struct o enum, patakbuhin ang `icode-gen` para buuin ang `*.icode.mbt` na code para sa encoding at decoding, at pagkatapos ay direktang tawagin ito：

```moonbit
// Direktang encoding at decoding
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Gamitin muli ang output buffer para mabawasan ang memory allocation
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// I-customize ang limitasyon sa haba ng decoding (laband ang malisyosong malformed input)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Mga Pangunahing Interface

- `encode`: I-serialize ang isang value na nagpapatupad ng `Encode` tungo sa isang deterministic na little-endian byte stream
- `encode_with_out`: Gamitin muli ang `Out` buffer para sa serialization
- `decode`: I-decode ang isang value na nagpapatupad ng `Decode` gamit ang default na limitasyon; maglalabas ng `IcodeError` kung mabigo
- `decode_with_limit`: I-decode gamit ang customized na limitasyon sa haba ng column
- `Out::new` / `Out::clear`: Gumawa at mag-reset ng isang reusable na encoding buffer
- `IcodeError`: Isang enum para sa mga error sa decoding (kabilang ang out-of-bounds, malformed encoding, pagkabigo sa UTF-8 validation, duplicate key, at iba pa)
