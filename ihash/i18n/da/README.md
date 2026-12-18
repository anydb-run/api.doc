# ihash

En hurtig bibliotek til hashing, XOF og springbare nøglestrømme baseret på AES-rundefunktioner og flerniveaus SIMD-træfoldning. Adfærden er i overensstemmelse med Rust-biblioteket [ihash](https://github.com/u220/ihash), og alle backend-mål giver identiske bitresultater.

Nativ-mål bruger ARMv8 Crypto AES samt x86_64 AVX-512 VAES / AES-NI (distribueret ved runtime, skalær fallback for processorer uden hardwareinstruktioner). Wasm-mål aktiverer SIMD128 VPERM AES, mens Wasm-GC- og JS-mål kører T-Table AES uden heap-allokering. Biblioteket tilbyder hashes med flere bitbredder, inkrementel hashing via `Hasher` samt `Stream`-nøglestrømslæsere, der understøtter `seek` / `fork`.

## Brugseksempel

Indfør i `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Beregn hashes med forskellige bitbredder, udfør inkrementel skrivning og udled deterministiske nøglestrømme:

```moonbit
// Beregn 64-bit- og 256-bit-hashes på én gang
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Udfør inkrementel streaming af forskellige skalærværdier og byteslices
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Opret en nøglestrøm, der kan positioneres tilfældigt (seek) og forgrenes (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Grænsefladebeskrivelse

### Hash-beregning

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: Modtager en zero-copy `BytesView` og en valgfri `seed` og beregner små-endian-hashes med forskellige bredder
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: Zero-copy-grænseflader til hashing af `FixedArray[Byte]`

### Inkrementel skrivning og streaming af nøgler

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Ydeevneevaluering

${ ./bench.md }

Se [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) for evalueringskode og plotningsscripts.
