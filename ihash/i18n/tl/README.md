# ihash

Isang mabilis na library para sa hashing, XOF, at jumpable na key stream na batay sa AES round function at multi-layer na SIMD tree folding; umaayon ang behavior sa Rust [ihash](https://github.com/u220/ihash) protocol, at pantay-pantay ang output bits sa bawat backend target.

Para sa mga Native target, ginagamit ang ARMv8 Crypto AES at x86_64 AVX-512 VAES / AES-NI (runtime dispatch, may scalar fallback para sa mga processor na walang hardware instruction); para sa Wasm target, naka-enable ang SIMD128 VPERM AES; para sa Wasm-GC at JS target, pinapatakbo ang zero-heap-allocation na T-Table AES. Nagbibigay ito ng mga summary na may iba't ibang width, incremental hashing gamit ang `Hasher`, at `Stream` key-stream reader na sumusuporta sa `seek` / `fork`.

## Halimbawa ng paggamit

I-import sa `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Kalkulahin ang mga summary na may iba't ibang bit width, magsulat nang incremental, at bumuo ng deterministic na key stream:

```moonbit
// Kalkulahin nang sabay-sabay ang 64-bit at 256-bit na summary
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Magsulat nang incremental sa pamamagitan ng stream para sa iba't ibang scalar at byte slice
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Gumawa ng key stream na maaaring i-seek (random access) at i-fork (branching)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Paliwanag sa interface

### Pagkalkula ng summary

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: tumatanggap ng zero-copy na `BytesView` at opsyonal na `seed`, at kinakalkula ang mga summary na may iba't ibang width sa little-endian
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: mga zero-copy na interface para sa summary na nakatuon sa `FixedArray[Byte]`

### Incremental na pagsulat at stream-based na key

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Pagsusuri sa performance

${ ./bench.md }

Ang source code para sa pagsusuri at script para sa pag-drawing ay makikita sa [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
