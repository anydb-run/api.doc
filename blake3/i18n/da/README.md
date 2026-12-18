# blake3

BLAKE3 kryptografisk hash- og delt Merkle-undertræ-valideringsbibliotek med grænseflader og adfærd, der er kompatible med Rust [b3_tree](https://github.com/u220/b3_tree) specifikation.

Understøtter engangshash, strømbaseret inkrementel resumé, XOF vilkårlig længde udvidet output, nøglebaseret meddelelsesautentificering, kontekstbaseret nøgleafledning, per-blok sub-hash-tilbagekald og strømbaseret delt-merge (`Merger`). På Native-mål aktiveres ARMv8 NEON samt x86_64 AVX-512F+BW / AVX2 runtime-dispatch C-udvidelser. På Wasm-mål aktiveres SIMD128 parallel komprimering. På Wasm-GC og JS-mål køres nul-tildelings skalar register-implementation.

## Anvendelseseksempler

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Beregn standard resumé, nøglehash og per-blok inkrementel merge:

```moonbit
// Standard engangshashing og slice-hashing
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Nøglebaseret autentificering og kontekstbaseret nøgleafledning
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Engangs-udskrift af per-blok sub-hash, bruges til genoptagelse og delt validering
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Uafhængig beregning af sub-hash for enkelt data-blok ved offset, derefter ordnet merge for at genskabe rod-hash
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Strømbaseret inkrementel hash, per-blok sub-hash-tilbagekald og strømbaseret rod-merge:

```moonbit
// Standard streamingtilførsel og udvidet output (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Strømmeskrivning med sub-hash-tilbagekald udløst ved blokgrænser
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Bruger strømbaseret merge-er til at skubbe sub-hash i rækkefølge for at genskabe rod-hash
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Interfacebeskrivelse

### Grundlæggende digest og nøgletilstande

- `empty_hash()`: Returnerer standard BLAKE3-resumé for tom input
- `hash(data)`: Beregner standard resumé for `BytesView`
- `hash_xof(data, out_len)`: Genererer en udvidelsesbar outputdigest med den angivne længde i bytes
- `keyed_hash(key, data)`: Bruger nøgle til at beregne BLAKE3-MAC
- `derive_key(context, key_material)`: Afleder nøgle baseret på domæneadskilte kontekststreng
- `hash_uint64_block(m0, ..., m15, block_len)`: Udfører nul-tildelings komprimering på enkelt blok indlæst i registrer og returnerer lille-endian første 64 bits heltal

### Delt undertræ og parallel merge

- `hash_with(data, on_block, block_size?)`: Itererer med 2s-potens blokstørrelse, udskriver per-blok `(offset, block_len, sub_hash)` og returnerer rod-hash
- `hash_blocks(data, block_size?)`: Returnerer `(root_hash, block_hashes)` tuple
- `part_hash(offset, is_only, data, block_size?)`: Uafhængig beregning af sub-hash for enkelt blok ved `offset`-aligneret position (sæt `is_only = true` hvis total længde ikke overstiger enkelt blok)
- `merge_root(hashes)`: Engangs-merge af ordnede per-blok sub-hash for at genskabe rod-resumé
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`, strømbaseret inkrementel merge af sub-hash

### Inkrementel streamingberegning og konstanter

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: Konstruér diverse strømbaserede hashere
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: Inkrementelt tilføj `BytesView` data, ekstrahér resumé eller nulstil tilstand
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: Standard længdekonstanter
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, tilbyder `message()` metode

## Ydeevnebenchmark

${ ./bench.md }

Vurderingskildekode og plotteskripter findes under [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
