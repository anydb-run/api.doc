# ihash

En hurtig hash-, XOF- og hoppbar nøkkelstrømbibliotek basert på AES-rundfunksjoner og flersjiktet SIMD-trefolding, med atferd som samsvarer med Rust-biblioteket [ihash](https://github.com/u220/ihash); alle backend-mål produserer identiske bitresultater.

Native-mål bruker ARMv8 Crypto AES og x86_64 AVX-512 VAES / AES-NI (distribueres ved kjøretid, med skalær fallback for prosessorer uten maskinvareinstruksjoner). Wasm-mål aktiverer SIMD128 VPERM AES, mens Wasm-GC- og JS-mål kjører T-Table AES uten heap-allokering. Biblioteket tilbyr sammendrag med flere bitbredder, inkrementell hashing via `Hasher` samt `Stream`-nøkkelstrømslesere som støtter `seek` / `fork`.

## Bruksempel

Inkluder i `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Beregn sammendrag med ulike bitbredder, skriv inkrementelt og utled deterministiske nøkkelstrømmer:

```moonbit
// Beregn 64-biters og 256-biters sammendrag i én operasjon
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Skriv inkrementelt til strømmer med ulike skalarverdier og bytesnitt
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Opprett en nøkkelstrøm som kan posisjoneres tilfeldig (seek) og forkles (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Grensesnittsdokumentasjon

### Sammendragsberegning

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: Tar imot en nullkopiert `BytesView` og et valgfritt `seed`, og beregner småendianske sammendrag med ulik bredde
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: Nullkopierte sammendragsgrensesnitt for `FixedArray[Byte]`

### Inkrementell skriving og strømmede nøkler

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Ytelsesmålinger

${ ./bench.md }

Kildekoden for målinger og skriptene for diagrammer finnes i [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
