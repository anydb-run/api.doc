# blake3

BLAKE3: bibliotekë hashe kriptografike dhe verifikimi i nënpemëve Merkle me blloqe, me ndërfaqe dhe sjellje të përputhshme me specifikimin Rust [b3_tree](https://github.com/u220/b3_tree).

Mbështet hashe njëherëshe, përmbledhje shtesë në rrjedhë, dalje XOF me gjatësi të çfarëdo, autentikim mesazhsh me çelës, nxjerrje çelësi me kontekst, thirrje kthimi për nënhashe të çdo blloku dhe bashkim bllokesh në rrjedhë (`Merger`). Për objektivat Native, aktivizon shpërndarjen në kohën e ekzekutimit të zgjerimeve C me ARMv8 NEON dhe x86_64 AVX-512F+BW / AVX2; për objektivat Wasm, aktivizon kompresim paralel SIMD128; për objektivat Wasm-GC dhe JS, ekzekuton implementim skalar me regjistra pa alokim.

## Shembuj përdorimi

Shtojeni në `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Llogaritni përmbledhjen standarde, hashe me çelës dhe bashkim shtesë sipas blloqeve:

```moonbit
// Hashe standarde njëherëshe dhe hashe të feli
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Autentikim me çelës dhe nxjerrje çelësi me kontekst
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Dalje njëherëshe e nënhasheve të çdo blloku, për vazhdim nga pika ndërprerjeje dhe verifikim bllok pas blloku
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Llogaritje e pavarur e nënhasheve të një blloku të vetëm të dhënash në ofshim, pastaj bashkim i renditur për të rikrijuar hashe rrënjore
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Hashe shtesë në rrjedhë, thirrje kthimi për nënhashe të çdo blloku dhe bashkim rrënjor në rrjedhë:

```moonbit
// Shkrim standard në rrjedhë dhe dalje e zgjeruar (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Shkrim në rrjedhë dhe aktivizim i thirrjeve kthimi për nënhashe në kufijtë e blloqeve
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Përdorni bashkuesin në rrjedhë për të futur nënhashe sipas rendit dhe për të rikrijuar hashe rrënjore
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Shpjegim i ndërfaqes

### Mënyrat bazë të përmbledhjes dhe të çelësit

- `empty_hash()`: kthen hashe-n standarde BLAKE3 për hyrje bosh
- `hash(data)`: llogarit hashe-n standarde të `BytesView`
- `hash_xof(data, out_len)`: gjeneron një hashe me dalje të zgjerueshme me gjatësi të caktuar në bajte
- `keyed_hash(key, data)`: llogarit BLAKE3-MAC duke përdorur një çelës
- `derive_key(context, key_material)`: nxjerr një çelës bazë në vargun e kontekstit për ndarjen e domenit
- `hash_uint64_block(m0, ..., m15, block_len)`: kryen kompresim pa alokim mbi një bllok të vetëm të ngarkuar në regjistrat e mesazhit dhe kthen 64 bitët e parë të numrit të plotë në renditje little-endian

### Nënpemët me blloqe dhe bashkim paralel

- `hash_with(data, on_block, block_size?)`: kalon sipas madhësisë së blloqeve (fuqi e 2), kthen `(offset, block_len, sub_hash)` për çdo bllok dhe kthen hashe-n rrënjore
- `hash_blocks(data, block_size?)`: kthen një tuple `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: llogarit në mënyrë të pavarur nënhashe-n e një blloku të vetëm të dhënash të rreshtuar në `offset` (kur gjatësia totale nuk e tejkalon atë të një blloku, vendosni `is_only = true`)
- `merge_root(hashes)`: bashkon njëherësh nënhashe të renditura të çdo blloku për të rikrijuar hashe-n rrënjore
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`; bashkim shtesë në rrjedhë i nënhasheve

### Llogaritje shtesë në rrjedhë dhe konstante

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: krijojnë lloje të ndryshme hashe-resh në rrjedhë
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: shtojnë shtesë të dhëna `BytesView`, nxjerrin hashe-n ose rrisin gjendjen
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: konstante standarde të gjatësisë
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`; ofron metodën `message()`

## Vlerësim i performancës

${ ./bench.md }

Kodi burimor i vlerësimit dhe skriptet e vizatimit gjenden në [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
