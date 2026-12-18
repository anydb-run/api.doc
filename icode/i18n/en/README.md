# anydb/icode

A columnar binary serialization and deserialization library for MoonBit, targeting both Native (LLVM) and Wasm-GC, with byte-for-byte little-endian wire-protocol interoperability with the Rust `icode` and JS `@i18n.site/icode` implementations.

Fields of the same type are regrouped into columns, combined with bit compression, PFOR exception patching, chunked string dictionaries, and v128 SIMD / scalar channels to balance high throughput with low encoded size.

## Installation & Setup

Add the runtime dependency to your project and install the code-generation CLI tool:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Configure `moon.pkg` in the package directory that requires encoding/decoding (using the MoonBit external tool attribute namespace `#icode.*`; with zero compiler warnings, no alerts need to be disabled):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Quick Start

Annotate a struct or enum with `#icode._` (or separately with `#icode.encode` / `#icode.decode`):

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

Run `icode-gen` to generate `*.icode.mbt` codec files in the same directory (use `icode-gen --check` in CI verification mode):

```bash
icode-gen
icode-gen --check
```

Serialize or deserialize directly in application code:

```moonbit
// Encode and decode directly
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Reuse the output buffer to reduce memory allocations
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Custom decode length limit (guard against malicious malformed input)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Module Layout

- `anydb/icode/lib`: core columnar binary runtime (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD and scalar compressed decoders)
- `anydb/icode/ast`: A `#icode.*` syntax parser and code generator library based on `moonbitlang/parser`
- `anydb/icode/icode-gen`: standalone executable code generation tool `icode-gen` that scans source code and emits `*.icode.mbt`

## Performance Benchmarks

Based on four benchmark suites — `log`, `mesh`, `minecraft_savedata`, and `mk48` — comparing the official `moonbitlang/protobuf` and `@json` on Native (Apple M2 Max) and Wasm-GC (moonrun release):

- Compared with `moonbitlang/protobuf`: dual-target serialization geometric mean throughput improves by 16.5x (Native 31.0x, Wasm-GC 8.8x), deserialization improves by 10.8x (Native 8.9x, Wasm-GC 13.0x), and raw size is reduced by 57.5%
- Compared with `core/json`: dual-target serialization geometric mean throughput improves by 23.6x (Native 33.1x, Wasm-GC 16.8x), deserialization improves by 28.8x (Native 26.7x, Wasm-GC 31.1x), and raw size is reduced by 87.6%

![MoonBit serialization and deserialization throughput comparison (Native and Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit encoded size comparison (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
