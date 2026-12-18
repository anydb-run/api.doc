# blake3

Leabharlann meacair chrioptagach BLAKE3 agus dearbhadh fo-chraicinn Merkle le blàthan, eadar-ghnìomh agus giùlan co-chòrdail ri sònrachadh Rust [b3_tree](https://github.com/u220/b3_tree).

A' cur taic ri meacair aon-ùine, geàrr-chunntas meudach sraice, toradh XOF le fad sam bith, dearbhadh teachdaireachd le euchd, leudachadh euchar le co-theacs, gairm air ais meacair-phàirteach gach blàth agus aonachadh sraice le blàthan (`Merger`). Air amasan Native, cuiridh e an comas leudachadh C a' toirt a-mach aig àm ruith le ARMv8 NEON is x86_64 AVX-512F+BW / AVX2; air amasan Wasm, cuiridh e an comas crùbadh co-shuidhichte SIMD128; air amasan Wasm-GC is JS, ruithidh e modh-obrach clàraichean sgalair gun allocaidhean.

## Eisimpleir cleachdaidh

Cuir a-steach ann am `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Àireamhaich an geàrr-chunntas stannardach, a' mheacair le euchd, agus an aonachadh meudach le blàthan:

```moonbit
// Hashachadh aon-ùine àbhaisteach agus hashachadh sleamhnachaidh
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Dearbhadh le iuchair agus sgaoileadh iuchair bho cho-theacsa
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Foillsich meacair-phàirteach gach blàth aon-ùine, airson ath-thòiseachadh bho bhearradh is dearbhadh le blàthan
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Àireamhaich meacair-phàirteach aon bhloc dàta aig sgaoileadh gu neo-eisimeileach, an uair sin aonachadh air òrdugh gus a' mheacair bhunasach a thilleadh
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Meacair meudach sraice, gairm air ais meacair-phàirteach gach blàth agus aonachadh sraice air a' bhunas:

```moonbit
// Sgrìobhadh sruthach àbhaisteach agus toradh leudaichte (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Sgrìobh gu sraic is briog gairm air ais meacair-phàirteach aig crìochan blàth
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Cleachd an aonachaire sraice gus meacairean-phàirteach a shlaodadh a-rèir òrdugh gus a' mheacair bhunasach a thilleadh
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Mìneachadh eadar-aghaidh

### Geàrr-chunntasan bunaiteach agus modhan iuchair

- `empty_hash()`: a' toirt air ais an geàrr-chunntas stannardach BLAKE3 freagarrach do bhuaidh falamh
- `hash(data)`: a' àireamhachadh geàrr-chunntas stannardach `BytesView`
- `hash_xof(data, out_len)`: geàrr-chunntas leudaichte a ghineadh leis an fhaid bait a chaidh ainmeachadh
- `keyed_hash(key, data)`: a' àireamhachadh BLAKE3-MAC le euchd
- `derive_key(context, key_material)`: leudachadh euchar stèidhichte air teacsa co-theacs le sgaraidh roinne
- `hash_uint64_block(m0, ..., m15, block_len)`: a' cur an gnìomh crùbadh gun allocaidhean air aon bhloc a chaidh a luchdachadh ann an clàraichean teachdaireachd, a' toirt air ais an chiad 64-bit san òrdugh little-endian

### Fo-chraicinn le blàthan agus aonachadh co-shuidhichte

- `hash_with(data, on_block, block_size?)`: a' siubhal le meud blàth mar chumhachd 2, a' foillseachadh `(offset, block_len, sub_hash)` gach blàth agus a' toirt air ais a' mheacair bhunasach
- `hash_blocks(data, block_size?)`: a' toirt air ais an tupail `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: a' àireamhachadh gu neo-eisimeileach meacair-phàirteach dàta aon bhloc aig àite còrdail ris an `offset` (cuir `is_only = true` nuair nach eil an fhad iomlan nas motha na aon bhloc)
- `merge_root(hashes)`: a' aonachadh meacairean-phàirteach gach blàth a-rèir òrdugh aon-ùine gus an geàrr-chunntas bunasach a thilleadh
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`, aonachadh meudach sraice de mheacairean-phàirteach

### Coimpiutachadh mean-fhàsach sruthach agus cunbhalain

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: togal seòrsaichean de mheacairean sraice
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: a' cur ris gu meudach dàta `BytesView`, a' togail a-mach an geàrr-chunntais no a' cur an stàit air ais
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: seasmhachain fad stannardach
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, a' cur `message()` ris

## Deuchainn coileanaidh

${ ./bench.md }

Faigh an tùs-chòd measaidh is na sgriobtan toraidh aig [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
