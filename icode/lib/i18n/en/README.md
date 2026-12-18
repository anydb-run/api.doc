# icode/lib

A core MoonBit library for columnar binary serialization and deserialization, targeting both Native (LLVM) and Wasm-GC.

Fields of the same kind are reorganized into columns and compressed, achieving both compact size and high throughput while maintaining little-endian wire protocol compatibility with the Rust version of `icode`.

## Performance Benchmarks

${ ./bench.md }

## Installation and Usage Examples

Install dependencies and code generation tools:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Import the runtime in `moon.pkg` (`#icode.*` belongs to the MoonBit external tool attribute namespace, zero compiler warnings):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Add the `#icode._` tag on a struct or enum, run `icode-gen` to generate the `*.icode.mbt` codec code, then call it directly:

```moonbit
// Encode and decode directly
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Reuse the output buffer to reduce memory allocations
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Set a custom decoding length limit (to guard against malicious malformed input)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Core API

- `encode`: Serializes a value implementing `Encode` into a deterministic little-endian byte stream
- `encode_with_out`: Reuses an `Out` buffer for serialization
- `decode`: Decodes a value implementing `Decode` using the default limit, raising `IcodeError` on failure
- `decode_with_limit`: Decodes using a custom column length limit
- `Out::new` / `Out::clear`: Create and reset a reusable encoding buffer
- `IcodeError`: Decoding error enum (including out-of-bounds errors, malformed encoding, UTF-8 validation failures, duplicate keys, etc.)
