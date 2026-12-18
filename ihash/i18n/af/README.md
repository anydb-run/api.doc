# ihash

Hoëspoed-hasj-, XOF- en springbare-sleutelstroombibliotheek gebaseer op AES-rondefunksies en meerlaagse SIMD-boomvouing, met gedrag wat ooreenstem met Rust se [ihash](https://github.com/u220/ihash)-protokol; alle agtergrondteikens lewer identiese bituitsette.

Vir Native-teikens word ARMv8 Crypto AES en x86_64 AVX-512 VAES / AES-NI gebruik (tydens uitvoering verdeel, met skalêre terugval vir verwerkers sonder hardeware-instruksies); Wasm-teikens skakel SIMD128 VPERM AES in, terwyl Wasm-GC- en JS-teikens T-Table AES sonder hoop-toewysing uitvoer. Dit bied opsommings met verskillende breedtes, inkrementele hashing via `Hasher`, en `Stream`-sleutelstroomlesers wat `seek` / `fork` ondersteun.

## Gebruiksvoorbeelde

Voeg dit in `moon.pkg` in:

```moonbit
import {
  "anydb/api/ihash",
}
```

Bereken opsommings met verskillende bitbreedtes, skryf inkrementeel en lei deterministiese sleutelstrome af:

```moonbit
// Bereken 64-bit- en 256-bit-opsommings in een keer
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Skryf verskillende skalêre waardes en greepsnitte inkrementeel as strome
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Skep 'n sleutelstroom wat ewekansig geposisioneer (seek) en vertak (fork) kan word
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Koppelvlak-uitleg

### Opsommingberekening

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: aanvaar 'n kopieervrye `BytesView` en 'n opsionele `seed`, en bereken opsommings met verskillende breedtes in klein-einde-formaat
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: kopieervrye opsommingkoppelvlakke vir `FixedArray[Byte]`

### Inkrementele skrywing en stroomsleutels

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Prestasie-evaluering

${ ./bench.md }

Die evalueringbronkode en grafiekskripsie is beskikbaar by [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
