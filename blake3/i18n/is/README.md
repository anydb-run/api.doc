# blake3

BLAKE3 kryptógrafískt hash- og Merkle-undirréttaðvottunarbúnaðarbiblíótekur, með viðmóti og hegðun samstilltu við Rust [b3_tree](https://github.com/u220/b3_tree) staðalinn.

Styður einu sinnis hash, streymandi aukna samantekt, XOF úttak með vali lengd, lykil-vottun skilaboða, leidingu lykla út frá samhengi, afturkall fyrir undirhash hverrar blokkar og streymandi blokkasameiningu (`Merger`). Á Native-markmiðum virkjar það ARMv8 NEON og x86_64 AVX-512F+BW / AVX2 og dreifir C-aðföngum á keyrslutíma; á Wasm-markmiðum virkjar það SIMD128 samhliða þjöppun; á Wasm-GC- og JS-markmiðum keyrir það skalar-registratorútfærslu án minnisúthlutunar.

## Dæmi um notkun

Leiðið inn í `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Reiknið staðlaða samantekt, lykla-hash og aukna blokkasameiningu:

```moonbit
// Staðlað einu sinnis hash og skurðhash
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Lykilvottun og leidingu lykla út frá samhengi
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Einu sinnis úttak á undirhash hverrar blokkar, til að halda áfram eftir bilun og votta blokkir
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Reiknið sjálfstætt undirhash eina gagnaþáttar við tiltekinn hliðrun og sameinið í réttri röð til að endurskapa rót-hash
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Streymandi aukin hash, afturkall fyrir undirhash hverrar blokkar og streymandi rót-sameining:

```moonbit
// Staðlað streymandi skrif og úttak með lengingu (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Streymandi skrif og afturkall fyrir undirhash þegar blokkarmörk eru náð
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Notið streymandi sameiningarhluta til að færa inn undirhash í réttri röð og endurskapa rót-hash
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Lýsing á viðmóti

### Grunn-samantekt og lyklalíkan

- `empty_hash()`: skilar staðlaðri BLAKE3-samantekt fyrir tómt inntak
- `hash(data)`: reiknar staðlaða samantekt fyrir `BytesView`
- `hash_xof(data, out_len)`: býr til úttakssamantekt með tiltekinni lengd í bytes
- `keyed_hash(key, data)`: reiknar BLAKE3-MAC með lykli
- `derive_key(context, key_material)`: leiðir út lykil út frá samhengisstreng með sviðsskilnaði
- `hash_uint64_block(m0, ..., m15, block_len)`: framkvæmir minnisúthlutanarlaus þjöppun á einni blokk sem er lögð í skilaboðaregistrator og skilar fyrstu 64 bitum sem heiltala í litla-endanlegri röð

### Blokk-undirrætta og samhlið sameining

- `hash_with(data, on_block, block_size?)`: fer yfir gögn með blokkastærð sem er veldi af 2, skilar `(offset, block_len, sub_hash)` fyrir hverja blokk og skilar rót-hash
- `hash_blocks(data, block_size?)`: skilar `(root_hash, block_hashes)` tupli
- `part_hash(offset, is_only, data, block_size?)`: reiknar sjálfstætt undirhash eina gagnaþáttar sem er stilltur við `offset` (setjið `is_only = true` þegar heildarlengd er ekki meiri en ein blokk)
- `merge_root(hashes)`: sameinar í einu skrefi raðaðar undirhash blokkanna og endurskapar rót-samantekt
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`, til streymandi aukinnar sameiningar undirhash

### Strauminnri aukandi útreikningar og fastar

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: Smíða ýmsar tegundir af straumhashara
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: Bæta `BytesView`-gögnum aukandi, sækja útdrátt eða endurstilla ástand
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: Staðlaðir lengdarfastar
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, veitir `message()`-aðferð

## Afkastamælingar

${ ./bench.md }

Heimildarkóði matsmælinga og teikningarskriftir sjá í [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
