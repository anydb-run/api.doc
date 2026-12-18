# blake3

Llyfrgell hash criptograffig BLAKE3 a gwirio coed is-derbynnau Merkle mewn blociau, gyda rhyngwyneb a pherthynas sy'n gydnaws â manyleb [b3_tree](https://github.com/u220/b3_tree) Rust.

Cefnogir hash un tro, crynodebau cynyddol llifol, allbwn estynedig hyd amrywiol XOF, dilysiad neges â allwedd, deillio allwedd o gyd-destun, galwadau cefn is-hash pob bloc a chyfuno blociau llifol (`Merger`); ar nodweddion Native, mae'n galluogi estyniadau C a reolir ar adeg rhedeg gyda NEON ARMv8 a AVX-512F+BW / AVX2 x86_64; ar nodweddion Wasm, mae'n galluogi cywasgu paralel SIMD128; ar nodweddion Wasm-GC a JS, mae'n rhedeg weithrediad cofrestri sgalar heb neilltuo adnoddau.

## Enghreifftiau o ddefnydd

Yn `moon.pkg`, ymgorfforwch:

```moonbit
import {
  "anydb/api/blake3",
}
```

Cyfrifo crynodeb safonol, hash allweddol a chyfuno cynyddol fesul bloc:

```moonbit
// Hash un tro safonol a hash slywiau
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Dilysiad allweddol a deillio allwedd o gyd-destun
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Allbwn un tro o is-hash pob bloc, ar gyfer parhau o bwynt torri a gwirio blociau
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Cyfrifo'n annibynnol is-hash un bloc data ar y swyddogaeth, yna eu cyfuno mewn trefn i adfer y hash gwreiddyn
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Hash cynyddol llifol, galwadau cefn is-hash pob bloc a chyfuno gwreiddyn llifol:

```moonbit
// Sgrifennu llifol safonol ac allbwn estynedig (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Sgrifennu llifol a thrigio galwadau cefn is-hash ar ffiniau blociau
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Defnyddio cyfunydd llifol i bwyso is-hash mewn trefn i adfer y hash gwreiddyn
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Esboniad y rhyngwyneb

### Crynodebau sylfaenol a phatrymau allwedd

- `empty_hash()`: yn dychwelyd y crynodeb BLAKE3 safonol ar gyfer mewnbwn gwag
- `hash(data)`: yn cyfrifo'r crynodeb safonol ar gyfer `BytesView`
- `hash_xof(data, out_len)`: yn cynhyrchu crynodeb allbwn estynedig â hyd y nifer o byte a benodir
- `keyed_hash(key, data)`: yn defnyddio allwedd i gyfrifo BLAKE3-MAC
- `derive_key(context, key_material)`: yn deillio allwedd ar sail llythrennau cyd-destun gwahanu parth
- `hash_uint64_block(m0, ..., m15, block_len)`: yn gywasgu bloc unigol wedi'i lwytho i gofrestri neges heb neilltuo adnoddau, ac yn dychwelyd y 64 bit cyntaf mewn trefn little-endian

### Coed is-derbynnau blociau a chyfuno paralel

- `hash_with(data, on_block, block_size?)`: yn crwydro yn ôl maint bloc sy'n pŵer o 2, yn cynhyrchu `(offset, block_len, sub_hash)` ar gyfer pob bloc, ac yn dychwelyd y hash gwreiddyn
- `hash_blocks(data, block_size?)`: yn dychwelyd y tŵbl `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: yn cyfrifo'n annibynnol is-hash un bloc data ar safle aliniad `offset` (os yw'r hyd cyfan ddim yn fwy na maint un bloc, gosodwch `is_only = true`)
- `merge_root(hashes)`: yn cyfuno is-hash pob bloc mewn trefn i adfer y crynodeb gwreiddyn mewn un cam
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`, ar gyfer cyfuno cynyddol is-hash mewn llif

### Cyfrifiad cynyddol llifol a chysonion

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: yn adeiladu mathau gwahanol o fhasheir llifol
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: yn ychwanegu data `BytesView` yn gynyddol, yn dynodi'r crynodeb, neu'n ailosod y cyflwr
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: cysonion hyd safonol
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, gyda'r dull `message()`

## Asesiad perfformiad

${ ./bench.md }

Gweler [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) am y ffynhonnell asesiad a'r sgriptiau graffu.
