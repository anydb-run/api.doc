# ihash

Eit raskt bibliotek for hashing, XOF og jumpable nøkkelstraumar, basert på AES-rundfunksjonar og fleirlags SIMD-trefolding. Atferda samsvarar med Rust-protokollen [ihash](https://github.com/u220/ihash), og alle backend-mål gir bit-identiske resultat.

Native-mål brukar ARMv8 Crypto AES og x86_64 AVX-512 VAES / AES-NI (distribusjon ved køyretid, med skalær tilbakefall for prosessorar utan maskinvarestøytte instruksjonar). Wasm-mål brukar SIMD128 VPERM AES, medan Wasm-GC- og JS-mål køyrer T-Table AES utan haugeallokering. Biblioteket gir summar med fleire breiddar, inkrementell hashing med `Hasher` og `Stream`-nøkkelstraumlesarar som støttar `seek` / `fork`.

## Brukarsdøme

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Berekne summar med ulike bitbreiddar, skriv inkrementelt og utled deterministiske nøkkelstraumar:

```moonbit
// Berekn 64-bitars og 256-bitars summar på eitt slag
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Skriv inkrementelt fleire skalarar og byte-slicar i straumform
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Opprett ein nøkkelstraum som kan posisjonast tilfeldig (seek) og greinast (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Grensesnitt

### Summaberekning

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: Tek imot ein nullkopi-`BytesView` og ein valfri `seed` for å berekne summar med ulike breiddar i little-endian
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: Nullkopi-grensesnitt for summar over `FixedArray[Byte]`

### Inkrementell skriving og straumbaserte nøklar

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Prestasjonstest

${ ./bench.md }

Kjeldkode for testar og skript for graftegning finn du i [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
