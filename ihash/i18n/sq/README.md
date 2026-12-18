# ihash

Librari e shpejtë për hashe, XOF dhe rrjedha çelësh me kapërcim, bazuar në funksionet e raundeve AES dhe të palosjes me pemë SIMD me shumë shtresa; sjellja përputhet me protokollin [ihash](https://github.com/u220/ihash) të Rust-it, me rezultate bitore identike për çdo objektiv backend.

Objektivat Native përdorin AES të kriptografisë ARMv8 dhe VAES / AES-NI me AVX-512 x86_64 (shpërndarje në kohën e ekzekutimit, me kthim skalar për procesorë pa udhëzime harduerike); objektivi Wasm aktivizon AES me SIMD128 VPERM, ndërsa objektivat Wasm-GC dhe JS ekzekutojnë AES me T-Table pa alokim në grumbull. Ofrohen hashe me gjerësi të ndryshme, hasje shtesë përmes `Hasher` dhe lexuesi i rrjedhës së çelësave `Stream`, i cili mbështet `seek` / `fork`.

## Shembull përdorimi

Importojeni në `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Llogaritni hashe me gjerësi bitore të ndryshme, shkruani në mënyrë shtesë dhe nxirrni rrjedha çelësh deterministe:

```moonbit
// Llogaritni njëherësh hashe 64-bitëshe dhe 256-bitëshe
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Shkruani në mënyrë shtesë dhe rrjedhëse vlera skalare dhe feta bajtesh
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Krijoni një rrjedhë çelësh me pozicionim të rastësishëm (seek) dhe degëzim (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Përshkrimi i ndërfaqes

### Llogaritja e hasheve

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: pranojnë një `BytesView` pa kopjim dhe, opsionalisht, një `seed`, duke llogaritur hashe me gjerësi të ndryshme në renditje little-endian
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: ndërfaqe hasjeje pa kopjim për `FixedArray[Byte]`

### Shkrimi shtesë dhe rrjedhat e çelësave

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Vlerësimi i performancës

${ ./bench.md }

Kodi burimor i vlerësimit dhe skripti i vizatimit gjenden në [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
