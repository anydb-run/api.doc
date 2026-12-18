# ihash

Höghastighetsbibliotek för hashning, XOF och sökbar nyckelström baserat på AES-rundfunktioner och flerskiktad SIMD-trädvektorfällning; beteendet är kompatibelt med Rust-biblioteket [ihash](https://github.com/u220/ihash) och alla backend-mål ger bitidentiskt utdata.

Nativa mål använder ARMv8 Crypto AES och x86_64 AVX-512 VAES / AES-NI (distribueras vid körning, med skalär fallback för processorer utan hårdvaruinstruktioner); Wasm-mål aktiverar SIMD128 VPERM AES; Wasm-GC- och JS-mål kör T-Table AES utan heap-allokering. Erbjuder sammanfattningar med flera bredder, `Hasher` för inkrementell hashning samt `Stream`-nyckelströmsläsare med stöd för `seek` / `fork`.

## Användningsexempel

Importera i `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Beräkna sammanfattningar med flera bitbredder, skriv inkrementellt och härled deterministiska nyckelströmmar:

```moonbit
// Beräkna 64-bitars och 256-bitars sammanfattningar i ett svep
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Skriv inkrementellt strömförte skalära värden och byte-slices
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Skapa en nyckelström som stöder slumpmässig positionering (seek) och förgrening (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Gränssnittsbeskrivning

### Sammanfattningsberäkning

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: Tar emot en nollkopierad `BytesView` med valfri `seed` och beräknar sammanfattningar med olika bredder i little-endian-format
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: Nollkopierade sammanfattningsgränssnitt för `FixedArray[Byte]`

### Inkrementell skrivning och strömmade nycklar

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Prestandautvärdering

${ ./bench.md }

Källkod och skript för prestandadiagram finns i [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
