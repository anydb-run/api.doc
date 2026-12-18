# blake3

Kûnîbexana hashîfîkera krîptografîk a BLAKE3 û lêzkirina binşaxê Merkle bi perçeyî ye; rûyê û tevgera wê bi standarda Rust [b3_tree](https://github.com/u220/b3_tree) re li hev hatiye.

Destûnide di hashîfîkirina carî, xulasana herikîn a zêdekirî, derbarbûna XOF bi dirêjahiya erêyî, bawerkirina mîsyenê bi bîranîn, derbaskirina bîranînê bi konteksta dabeşkirina qadê, banga sub-hash a her perçeyê û yekkirina herikîna perçeyan (`Merger`) de; li armancên Native extensionên C yên parvekirina bûyerî ya ARMv8 NEON û x86_64 AVX-512F+BW / AVX2 çalak dike, li armancên Wasm pêvekirina paralel a SIMD128 çalak dike, li armancên Wasm-GC û JS pêşbarkirina bê-allokasyon a skalar û regîstera dîdar pêş xîne.

## Mînakên bikaranînê

Di `moon.pkg` de bide navxistin:

```moonbit
import {
  "anydb/api/blake3",
}
```

Hesabkirina xulasana standart, hashîfîkirina bi bîranîn û yekkirina zêdekirî bi perçeyî:

```moonbit
// Hashkirina yekcarî ya standard û hashkirina parçeyan
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Piştrastkirina bi mifteyê û derxistina mifteyê ji kontekstê
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Derxistina sub-hash a her perçeyê bi carî, ji bo ji nû ve destpêkirina veguhestinê ji xala bişkirî û lêzkirina perçeyî
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Hesabkirina serbixwe ya sub-hash a perçeyek daneyê li cihê offset, paşê yekkirina rêzkirî ji bo veguherandina root hash
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Hashîfîkirina herikîn a zêdekirî, banga sub-hash a her perçeyê û yekkirina root a herikîn:

```moonbit
// Nivîsandina herikbar a standard û derxistina firehkirî (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Nivîsandina herikîn û banga sub-hash li sînorên perçeyan
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Bikaranîna yekkirina herikîn bo rêzkirî xistin sub-hash ji bo veguherandina root hash
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Şiroveya navgînan

### Kurtasiya bingehîn û modên mifteyê

- `empty_hash()`: Xulasana BLAKE3 ya standart a têkildarî bûnî xalê vedigere
- `hash(data)`: Xulasana standard a `BytesView` hesab dike
- `hash_xof(data, out_len)`: Hasha derxistina firehkirî bi dirêjahiya byteyan a diyarkirî çêdike
- `keyed_hash(key, data)`: BLAKE3-MAC bi bîranînê hesab dike
- `derive_key(context, key_material)`: Bîranînê bi stringa konteksta dabeşkirina qadê derdixe
- `hash_uint64_block(m0, ..., m15, block_len)`: Pêvekirina bê-allokasyon a perçeyekê ya di regîstera mîsyenê de pêş xîne û pîşta 64 bitan bi rêza little-endian vedigere

### Binşaxa perçeyî û yekkirina paralel

- `hash_with(data, on_block, block_size?)`: Bi mezinahiya perçeyê ya hêza 2 ve derbas dibe, `(offset, block_len, sub_hash)` a her perçeyê derdixe û root hash vedigere
- `hash_blocks(data, block_size?)`: `(root_hash, block_hashes)` tuple vedigere
- `part_hash(offset, is_only, data, block_size?)`: Sub-hash a daneya perçeyekê li cihê lihevhatina `offset` bi serbixwî hesab dike (gava dirêjahiya giştî ji perçeyekê zêdetir nabe `is_only = true` set dike)
- `merge_root(hashes)`: Sub-hashên perçeyî yên rêzkirî bi carî yek dike û xulasana root vedigere
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`, yekkirina zêdekirî ya herikîn a sub-hash

### Hesabkirina zêdekirî ya herikbar û sabît

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: Avakirina hashîfîkerên herikînê yên cûda
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: Zêdekirina daneya `BytesView` bi awayê zêdekirî, xulasana derxistinê an ji nû ve destpêkirina rewşê
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: Sabîtên dirêjahiya standard
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, metoda `message()` peyda dike

## Nirxandina performansê

${ ./bench.md }

Ji bo çavkanîya koda ceribandinê û skriptên xêzkirinê binêre [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
