# blake3

BLAKE3-bibliotek for kryptografisk hashing og blokkbasert Merkle-trevalidering, med grensesnitt og åtferd som er kompatibelt med Rust-spesifikasjonen [b3_tree](https://github.com/u220/b3_tree).

Støttar éin-gongs-hashing, strøymande inkrementell digest, XOF-utvidingsutdata med vilkårleg lengd, nøkkelbasert meldingsautentisering, utleiing av nøklar frå kontekst, tilbakekall for underhashen til kvar blokk og strøymande samanslåing av blokkar (`Merger`). For Native-mål aktiverer det ARMv8 NEON og distribuerer C-utvidingar ved køyretid med x86_64 AVX-512F+BW / AVX2. For Wasm-mål aktiverer det SIMD128-parallel komprimering. For Wasm-GC- og JS-mål køyrer det ein null-allocerande skalarregisterimplementasjon.

## Brukardøme

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Berekn standarddigest, nøkkelhash og inkrementell samanslåing per blokk:

```moonbit
// Standard éin-gongs-hashing og hash av delar
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Nøkkelautentisering og utleiing av kontekstnøklar
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Skriv ut underhashen til kvar blokk i éin gong, for å halde fram frå avbrot og blokkvalidering
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Reknar ut underhashen til éin enkelt datablokk ved gjeve forskyving, og slår deretter underhashane saman i rett rekkjefølgje for å gjenopprette rothashen
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Strøymande inkrementell hashing, tilbakekall for underhashen til kvar blokk og strøymande samanslåing av rothashen:

```moonbit
// Standard streaminginnskriving og utvidingsutgang (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Skriv data strøymande og utløyser underhash-tilbakekall ved blokkgrensar
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Brukar ein strøymande samanslåar til å føre inn underhashar i rekkjefølgje og gjenopprette rothashen
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Grensesnittsdokumentasjon

### Grunnleggjande samandrag og nøkkelmodus

- `empty_hash()`: Returnerer standard BLAKE3-digesten for tom inndata
- `hash(data)`: Bereknar standarddigesten for `BytesView`
- `hash_xof(data, out_len)`: Genererer eit utvidingsutgangssamandrag med ei angjeven lengd i byte
- `keyed_hash(key, data)`: Brukar ein nøkkel til å berekne BLAKE3-MAC
- `derive_key(context, key_material)`: Leier ut ein nøkkel basert på ein kontekststreng med domeneseparasjon
- `hash_uint64_block(m0, ..., m15, block_len)`: Utfører null-allocerande komprimering på éin blokk som er lasta i meldingsregistera og returnerer dei første 64 bitane som heiltal i little-endian-rekkjefølgje

### Blokkbaserte Merkle-undertre og parallell samanslåing

- `hash_with(data, on_block, block_size?)`: Går gjennom inndataa med ein blokkstorleik som er ein potens av 2, skriv ut kvar blokk som `(offset, block_len, sub_hash)` og returnerer rothashen
- `hash_blocks(data, block_size?)`: Returnerer tupelen `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: Reknar ut underhashen til éin blokk med inndata som er justert til `offset` (set `is_only = true` dersom den totale lengda ikkje overstig blokkstorleiken)
- `merge_root(hashes)`: Slår på éin gong saman underhashane for kvar blokk i rett rekkjefølgje og gjenoppretter rotdigesten
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` – strøymande inkrementell samanslåing av underhashar

### Inkrementell streamingberekning og konstantar

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: Konstruerer ulike typar strøymande hasharar
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: Legg inkrementelt til `BytesView`-data, hentar ut digesten eller nullstill tilstanden
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: Konstantar for standardlengder
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, med metoden `message()`

## Prestasjonsvurdering

${ ./bench.md }

Testkode og skript for diagram finst i [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
