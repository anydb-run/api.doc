# blake3

BLAKE3-bibliotheek voor cryptografische hashing en Merkle-subtree-verificatie per blok, met een interface en gedrag dat compatibel is met de Rust [b3_tree](https://github.com/u220/b3_tree)-specificatie.

Ondersteunt one-time hashing, incrementele streaming-samenvattingen, XOF-uitvoer met willekeurige lengte, sleutel-gebaseerde berichtauthenticatie, contextuele sleutelafleiding, callbacks voor subhashes per blok en gestreamde samenvoeging van blokken (`Merger`). Voor Native-doelstellingen worden C-uitbreidingen ingeschakeld die ARMv8 NEON en x86_64 AVX-512F+BW / AVX2 tijdens runtime benutten. Voor Wasm-doelstellingen wordt SIMD128-parallelle compressie ingeschakeld, en voor Wasm-GC- en JS-doelstellingen wordt een zero-allocation implementatie met scalaire registers gebruikt.

## Gebruiksvoorbeelden

Importeer in `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Bereken standaard-samenvattingen, sleutelhashes en incrementele samenvoeging per blok:

```moonbit
// Standaard eenmalige hashing en slice-hashing
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Keyed authenticatie en contextuele sleutelafleiding
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Geef in één keer de subhash per blok terug, voor hervatten na onderbrekingen en blokverificatie
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Bereken onafhankelijk de subhash van één datablok op een bepaalde offset en voeg ze vervolgens in de juiste volgorde samen om de root-hash te herstellen
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Gestreamde incrementele hashing, callbacks voor subhashes per blok en gestreamde root-samenvoeging:

```moonbit
// Standaard streaming-schrijven en uitgebreide output (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Schrijf gestreamd en activeer subhash-callbacks bij blokgrenzen
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Gebruik een gestreamde samenvoeger om subhashes in de juiste volgorde toe te voegen en de root-hash te herstellen
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Interfacebeschrijving

### Basisdigests en key-modi

- `empty_hash()`: geeft de standaard BLAKE3-samenvatting voor een lege invoer terug
- `hash(data)`: berekent de standaard-samenvatting van een `BytesView`
- `hash_xof(data, out_len)`: genereert een uitbreidbare output-digest van de opgegeven lengte in bytes
- `keyed_hash(key, data)`: berekent een BLAKE3-MAC met een sleutel
- `derive_key(context, key_material)`: leidt een sleutel af op basis van een domeinscheidende contextstring
- `hash_uint64_block(m0, ..., m15, block_len)`: voert zero-allocation compressie uit op één blok dat in berichtregisters is geladen en geeft de eerste 64 bits in little-endian-volgorde terug

### Subtrees per blok en parallelle samenvoeging

- `hash_with(data, on_block, block_size?)`: doorloopt de invoer met een blokgrootte die een macht van 2 is, geeft per blok `(offset, block_len, sub_hash)` terug en retourneert de root-hash
- `hash_blocks(data, block_size?)`: geeft een tuple `(root_hash, block_hashes)` terug
- `part_hash(offset, is_only, data, block_size?)`: berekent onafhankelijk de subhash van één datablok dat is uitgelijnd op `offset` (stel `is_only = true` als de totale lengte niet groter is dan één blok)
- `merge_root(hashes)`: voegt in één keer de gesorteerde subhashes per blok samen om de rootsamenvatting te herstellen
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`, voor gestreamde incrementele samenvoeging van subhashes

### Incrementele streaming-berekening en constanten

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: creëert verschillende soorten gestreamde hashers
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: voegt incrementeel `BytesView`-data toe, extraheert een samenvatting of reset de status
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: constanten voor standaardlengtes
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, met een `message()`-methode

## Prestatie-evaluatie

${ ./bench.md }

De benchmarkbroncode en teken-scripts zijn te vinden in [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
