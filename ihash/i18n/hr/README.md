# ihash

Brza biblioteka za haširanje, XOF i preskočive ključne tokove, zasnovana na AES-ovim rundnim funkcijama i višeslojnom SIMD stablastom presijecanju, ponašanjem usklađena s protokolom Rust [ihash](https://github.com/u220/ihash), uz identične bitne izlaze za sve ciljne arhitekture.

Za Native ciljeve koriste se ARMv8 Crypto AES i x86_64 AVX-512 VAES / AES-NI (distribucija u vrijeme izvršavanja, skalarni fallback za procesore bez hardverskih instrukcija); Wasm cilj koristi SIMD128 VPERM AES, a Wasm-GC i JS ciljevi pokreću T-Table AES bez alokacije na hrpi, uz sažeteke različitih širina, inkrementalno haširanje putem `Hasher`-a i čitač ključnih tokova `Stream` s podrškom za `seek` / `fork`.

## Primjeri upotrebe

Uvesti u `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Izračunati sažeteke različitih bitnih širina, inkrementalno zapisivanje i izvođenje determinističkih ključnih tokova:

```moonbit
// Jednokratno izračunati sažeteke širine 64 i 256 bita
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Inkrementalno strujno zapisivanje različitih skalara i bytesliceova
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Kreirati ključni tok s nasumičnim pozicioniranjem (seek) i grananjem (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Opis sučelja

### Izračunavanje sažetka

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: primaju `BytesView` bez kopiranja i, po želji, `seed`, te izračunavaju sažeteke različitih širina u little-endian formatu
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: sučelja za sažeteke bez kopiranja namijenjena tipu `FixedArray[Byte]`

### Inkrementalno zapisivanje i strujni ključevi

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Procjena performansi

${ ./bench.md }

Izvorni kod za procjenu i skripta za izradu grafikona dostupni su u [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
