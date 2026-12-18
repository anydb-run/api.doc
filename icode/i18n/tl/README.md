# anydb/icode

Isang columnar binary serialization at deserialization library ng MoonBit na para sa dual targets na Native (LLVM) at Wasm-GC, na byte-by-byte interoperable sa little-endian line protocol ng `icode` sa Rust at `@i18n.site/icode` sa JS.

Muling inayos ayon sa column ang magkakaparehong field, kasama ang bit compression, PFOR exception repair, string segment dictionary, at v128 SIMD / scalar channels, para sa mataas na throughput at maliit na encoding size.

## Pag-install at Pagsusunod

Idagdag ang runtime dependency sa proyekto at i-install ang command-line tool para sa code generation:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

I-configure ang `moon.pkg` sa package directory na nangangailangan ng encoding/decoding (gamit ang namespace ng external tool attribute ng MoonBit na `#icode.*`, zero warning sa compiler, walang kailangang pataks ang anumang alert)：

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Mabilis na Pagsisimula

Ilagay ang `#icode._` sa struct o enum (o maglagay ng sasadhing `#icode.encode` / `#icode.decode`)：

```moonbit
#icode._
pub enum Kind {
  Sensor
  Gateway
}

#icode._
pub struct Metric {
  id : UInt
  kind : Kind
  label : String
  value : Float
}
```

Patakbuhin ang `icode-gen` para i-generate ang `*.icode.mbt` encode/decode code sa parehong directory (gamitin ang `icode-gen --check` para sa CI verification mode):

```bash
icode-gen
icode-gen --check
```

Direktang i-serialize o i-deserialize sa business code:

```moonbit
// Direktang encoding at decoding
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Gamitin muli ang output buffer para mabawasan ang memory allocation
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Custom na maximum na haba ng decoding (para maiwasan ang malisyosong malformed input)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Mga Bahagi ng Module

- `anydb/icode/lib`: pangunahing columnar binary runtime (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD at scalar compression/decoder)
- `anydb/icode/ast`: library ng syntax parsing at code generation para sa `#icode.*` batay sa `moonbitlang/parser`
- `anydb/icode/icode-gen`: standalone executable code-generation tool na `icode-gen`, na nag-i-scan sa source code at nag-ge-generate ng `*.icode.mbt`

## Pagsusuri sa Performance

Batay sa apat na benchmark set na `log`, `mesh`, `minecraft_savedata`, at `mk48`, ikinumpara sa opisyal na `moonbitlang/protobuf` at `@json` sa Native (Apple M2 Max) at Wasm-GC (moonrun release):

- Kumpara sa `moonbitlang/protobuf`: nataas ng 16.5x ang geometric mean throughput sa dual-target serialization (Native 31.0x, Wasm-GC 8.8x), nataas ng 10.8x ang deserialization (Native 8.9x, Wasm-GC 13.0x), bumaba ng 57.5% ang raw size
- Kumpara sa `core/json`: nataas ng 23.6x ang geometric mean throughput sa dual-target serialization (Native 33.1x, Wasm-GC 16.8x), nataas ng 28.8x ang deserialization (Native 26.7x, Wasm-GC 31.1x), bumaba ng 87.6% ang raw size

![Paghahambing ng throughput sa serialization at deserialization ng MoonBit (Native at Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Paghahambing ng encoding size ng MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
