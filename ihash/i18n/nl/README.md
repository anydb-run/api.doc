# ihash

Een snelle hash-, XOF- en zoekbare sleutelstroombibliotheek, gebaseerd op AES-rondefuncties en meerlagige SIMD-boomvouwing, met gedrag dat overeenstemt met het Rust [ihash](https://github.com/u220/ihash)-protocol; de outputbits zijn identiek voor alle backenddoelen.

Native-doelen maken gebruik van ARMv8 Crypto AES en x86_64 AVX-512 VAES / AES-NI (runtime-distributie, scalaire fallback voor processoren zonder hardware-instructies); Wasm-doelen schakelen SIMD128 VPERM AES in, en Wasm-GC- en JS-doelen voeren T-Table AES uit zonder heap-allocatie; de bibliotheek biedt samenvattingen met verschillende breedtes, incrementele hashing via `Hasher` en een `Stream`-sleutelstroomlezer met `seek` / `fork`-ondersteuning.

## Gebruiksvoorbeeld

Importeer in `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Bereken samenvattingen met verschillende bitbreedtes, schrijf incrementeel en leid een deterministische sleutelstroom af:

```moonbit
// Bereken in één keer 64- en 256-bit samenvattingen
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Schrijf incrementeel via streams met verschillende scalairen en bytesnippets
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Maak een sleutelstroom die willekeurig gepositioneerd (seek) en vertakt (fork) kan worden
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Interfacebeschrijving

### Samenvattingen berekenen

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: nemen een zero-copy `BytesView` en een optionele `seed` aan en berekenen little-endian-samenvattingen met verschillende breedtes
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: zero-copy-samenvattingsinterfaces voor `FixedArray[Byte]`

### Incrementeel schrijven en gestreamde sleutels

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Prestatie-evaluatie

${ ./bench.md }

Zie de evaluatiebroncode en grafiekscripts in [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
