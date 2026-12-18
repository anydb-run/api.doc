# blake3

BLAKE3-kriptografiese hasj- en blokmerrkle-subboom-verifikasiebiblioteek, met 'n koppelvlak en gedrag wat versoenbaar is met die Rust [b3_tree](https://github.com/u220/b3_tree)-spesifikasie.

Ondersteun eenmalige hasjering, stromende inkrementele opsommings, XOF-uitbreidingsuitsette van enige lengte, sleutelboodskapautentisering, konteksgebaseerde sleutelafleiding, terugroepe vir elke bloksubhasj en stromende bloksamevoeging (`Merger`); op Native-teikens word ARMv8 NEON en x86_64 AVX-512F+BW / AVX2 tydens uitvoering versprei as C-uitbreidings, op Wasm-teikens word SIMD128-parallelle kompressie ingeskakel, en op Wasm-GC- en JS-teikens word 'n nultoewysing-skalêre registerimplementering uitgevoer.

## Gebruikvoorbeelde

Voeg dit in `moon.pkg` in:

```moonbit
import {
  "anydb/api/blake3",
}
```

Bereken standaardopsommings, sleutelhasje en inkrementele samevoeging per blok:

```moonbit
// Standaard eenmalige hashing en skyfiehashing
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Sleutelautentisering en konteks-sleutelafleiding
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Gee eenmalig elke bloksubhasj uit vir hervatting vanaf onderbrekings en blokontleding
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Bereken onafhanklik die subhasj van 'n enkele datablok by die verskuiwing, en voeg dan in volgorde saam om die wortelhasj te herstel
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Stromende inkrementele hasjering, terugroepe vir elke bloksubhasj en stromende wortelsamevoeging:

```moonbit
// Standaard stroomskrywing en uitgebreide uitset (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Skryf stromend en aktiveer 'n subhasj-terugroep by blokgrense
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Gebruik die stromende samevoeger om subhasje in volgorde in te voer en die wortelhasj te herstel
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Koppelvlakbeskrywing

### Basiese opsomming- en sleutelmodusse

- `empty_hash()`: gee die standaard BLAKE3-opsomming vir 'n leë invoer terug
- `hash(data)`: bereken die standaardopsomming van `BytesView`
- `hash_xof(data, out_len)`: genereer ’n uitbreidbare-uitsetopsomming met die opgegewe aantal grepe
- `keyed_hash(key, data)`: bereken BLAKE3-MAC met 'n sleutel
- `derive_key(context, key_material)`: lei 'n sleutel af op grond van 'n domeinskeidingskontekststring
- `hash_uint64_block(m0, ..., m15, block_len)`: voer 'n nultoewysingskompressie uit op 'n enkele blok wat in boodskapregister gelaai is, en gee die eerste 64 bit in klein-end-volgorde as heelgetal terug

### Bloksubbome en parallelle samevoeging

- `hash_with(data, on_block, block_size?)`: loop deur die invoer met 'n blokgrootte wat 'n mag van 2 is, gee vir elke blok `(offset, block_len, sub_hash)` uit en gee die wortelhasj terug
- `hash_blocks(data, block_size?)`: gee die tuple `(root_hash, block_hashes)` terug
- `part_hash(offset, is_only, data, block_size?)`: bereken onafhanklik die subhasj van 'n enkele datablok wat by `offset` uitgelyn is (stel `is_only = true` wanneer die totale lengte nie groter as 'n enkele blok is nie)
- `merge_root(hashes)`: voeg die geordende bloksubhasje eenmalig saam om die wortelopsomming te herstel
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`, vir stromende inkrementele samevoeging van subhasje

### Stroomgewyse inkrementele berekening en konstantes

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: konstrueer verskillende soorte stromende hasjers
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: voeg `BytesView`-data inkrementeel by, haal die opsomming uit of herstel die toestand
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: standaardlengtekonstantes
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, met 'n `message()`-metode

## Prestasie-evaluering

${ ./bench.md }

Sien [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) vir die evaluasiekode en grafiekskripte.
