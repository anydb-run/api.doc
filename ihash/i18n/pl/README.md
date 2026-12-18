# ihash

Biblioteka szybkich skrótów haszowych, XOF oraz strumieni kluczy z możliwością skoków, oparta na funkcji rund AES i wielopoziomowym drzewiastym składaniu SIMD; zachowuje zgodność z protokołem Rust [ihash](https://github.com/u220/ihash) – wszystkie cele backendowe wydają identyczne wyniki bitowe.

Cele natywne korzystają z ARMv8 Crypto AES oraz x86_64 AVX-512 VAES / AES-NI (dystrybucja w czasie wykonania, awaryjny tryb skalarny na procesorach bez instrukcji sprzętowych); cele Wasm włączają SIMD128 VPERM AES; cele Wasm-GC i JS uruchamiają T-Table AES bez alokacji na stercie. Biblioteka oferuje skróty o wielu szerokościach, inkrementalne haszowanie przez `Hasher` oraz odczytywany strumień kluczy `Stream` obsługujący `seek` / `fork`.

## Przykłady użycia

Wprowadź do `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Obliczaj skróty o różnych szerokościach bitowych, zapisuj dane inkrementalnie oraz generuj deterministyczne strumienie kluczy:

```moonbit
// Oblicz jednorazowo skróty 64-bitowe i 256-bitowe
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Inkrementalny zapis strumieniowy różnych typów skalarnych i wycinków bajtów
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Utwórz strumień kluczy z losowym pozycjonowaniem (seek) i rozwidlaniem (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Opis interfejsu

### Obliczanie skrótów

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: przyjmują bez kopiowania `BytesView` i opcjonalnie `seed`, obliczając skróty little-endian o różnych szerokościach
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: interfejsy obliczania skrótów bez kopiowania dla `FixedArray[Byte]`

### Inkrementalny zapis i strumienie kluczy

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Ocena wydajności

${ ./bench.md }

Kod źródłowy testów i skrypty do tworzenia wykresów znajdują się w [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
