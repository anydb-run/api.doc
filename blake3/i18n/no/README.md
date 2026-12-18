# blake3

BLAKE3-bibliotek for kryptografisk hashing og Merkle-undertrévalidering med blokkvis oppdeling, med grensesnitt og atferd som er kompatibel med Rust-[b3_tree](https://github.com/u220/b3_tree)-spesifikasjonen.

Støtter engangshashing, strømbasert inkrementell digest, XOF med vilkårlig lengde for utvidet utdata, nøkkelbasert meldingsautentisering, kontekstbasert nøkkelutledning, tilbakekall for underhash per blokk og strømbasert blokkvissammenslåing (`Merger`). For Native-mål aktiveres distribusjon ved kjøretid av C-utvidelser med ARMv8 NEON og x86_64 AVX-512F+BW / AVX2. For Wasm-mål aktiveres parallell komprimering med SIMD128, mens mål for Wasm-GC og JS kjører en nullallokerende skalarregisterimplementasjon.

## Brukseksempel

Inkluder i `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Beregn standard digest, nøkkelhash og inkrementell sammenslåing per blokk:

```moonbit
// Standard engangshashing og hashing av snitt
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Nøkkelautentisering og kontekstbasert nøkkelutledning
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Sender ut underhash for hver blokk på én gang, for gjenopptak fra avbruddspunkter og blokkvalidering
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Beregn uavhengig underhash for én enkelt datablokk ved et forskyvning, og slå deretter sammen i rekkefølge for å gjenopprette rothashen
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Strømbasert inkrementell hashing, tilbakekall for underhash per blokk og strømbasert rotsammenslåing:

```moonbit
// Standard strømskriving og utvidet utdata (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Strømskriving med utløsing av underhash-tilbakekall ved blokkgrenser
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Bruk strømbasert sammenslåer til å føre inn underhash i rekkefølge for å gjenopprette rothashen
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Grensesnittoversikt

### Grunnleggende digest- og nøkkelmoduser

- `empty_hash()`: Returnerer standard BLAKE3-digest for tom inndata
- `hash(data)`: Beregner standard digest for en `BytesView`
- `hash_xof(data, out_len)`: Genererer en utvidbar utdatadigest med angitt antall byte
- `keyed_hash(key, data)`: Beregner BLAKE3-MAC med en nøkkel
- `derive_key(context, key_material)`: Utleder en nøkkel basert på en domeneseparert kontekststreng
- `hash_uint64_block(m0, ..., m15, block_len)`: Utfører nullallokerende komprimering av én blokk lastet inn i meldingsregisteret og returnerer de første 64 bitene som heltall i little-endian-rekkefølge

### Blokkvise undertrær og parallell sammenslåing

- `hash_with(data, on_block, block_size?)`: Itererer over blokker med blokkstørrelse som er en potens av 2, sender ut `(offset, block_len, sub_hash)` for hver blokk og returnerer rothashen
- `hash_blocks(data, block_size?)`: Returnerer tuplet `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: Beregner uavhengig underhashen for én blokk med data justert til `offset` (sett `is_only = true` dersom total lengde ikke overstiger én blokk)
- `merge_root(hashes)`: Slår sammen de ordnede delhashene for å rekonstruere rotsummen i én operasjon
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`, strømvis inkrementell sammenslåing av delhasher

### Strømvis inkrementell beregning og konstanter

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: Oppretter ulike typer strømbaserte hashere
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: Inkrementelt legger til `BytesView`-data, henter ut rotsummen eller tilbakestiller tilstanden
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: Standardlengdekonstanter
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, tilbyr metoden `message()`

## Ytelsesvurdering

${ ./bench.md }

Kildekoden for vurderingen og skriptene for plot finnes i [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
