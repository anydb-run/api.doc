# ihash

A high-speed hashing, XOF, and jumpable key-stream library built on AES round functions and multi-level SIMD tree folding, behaviorally aligned with the Rust [ihash](https://github.com/u220/ihash) protocol, with bit-identical outputs across all backend targets.

Native targets use ARMv8 Crypto AES and x86_64 AVX-512 VAES / AES-NI (runtime dispatch with scalar fallback for processors without hardware instructions). Wasm targets enable SIMD128 VPERM AES, while Wasm-GC and JS targets run zero-heap-allocation T-Table AES. Multi-width digests, an incremental `Hasher`, and a `Stream` key-stream reader supporting `seek` / `fork` are provided.

## Usage Examples

Import in `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Compute digests of multiple bit widths, perform incremental writes, and derive deterministic key streams:

```moonbit
// Compute 64-bit and 256-bit digests in one shot
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Incrementally stream-write various scalars and byte slices
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Create a key stream supporting random access (seek) and branching (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Interface Reference

### Digest Computation

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: Accepts a zero-copy `BytesView` and an optional `seed` to compute little-endian digests of varying widths
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: Zero-copy digest interface for `FixedArray[Byte]`

### Incremental Writes and Streamed Keys

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Performance Evaluation

${ ./bench.md }

Benchmark source code and plotting scripts are available at [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
