# blake3

Maktaba ya uhasishaji wa kisimulizi wa BLAKE3 na uthibitishaji wa miti-Merkle ya vipande, yenye kiolesura na tabia zinazolingana na vigezo vya Rust [b3_tree](https://github.com/u220/b3_tree).

Inaunga mkono uhasheji wa mara moja, muhtasari wa ongezeko wa mtiririko, toleo la XOF lenye urefu wowote, uthibitishaji wa ujumbe wenye ufunguo, utokanishaji wa ufunguo kutoka muktadha, marejeo ya uhasheji mdogo wa kila kipande na muunganishaji wa mtiririko wa vipande (`Merger`). Kwa malengo ya Native, huweka upanuzi wa C unaoitumia ARMv8 NEON na x86_64 AVX-512F+BW / AVX2 wakati wa utekelezaji; kwa malengo ya Wasm, huweka ukandamizaji sambamba wa SIMD128; kwa malengo ya Wasm-GC na JS, hutekeleza wasilaha za scalar bila kutenga nafasi.

## Mifano ya matumizi

Ingiza katika `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Kokotoa muhtasari wa kawaida, uhasheji wenye ufunguo na muunganishaji wa ongezeko kwa vipande:

```moonbit
// Uhasheji wa kawaida wa mara moja na uhasheji wa vipande
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Uthibitishaji wenye ufunguo na utokanishaji wa ufunguo kutoka muktadha
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Tolea uhasheji mdogo wa kila kipande mara moja, kwa ajili ya kuendeleza kutoka sehemu iliyoumama na uthibitishaji wa vipande
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Kokotoa kando uhasheji mdogo wa kipande kimoja cha data katika ofseti, kisha muunganishe kwa mpangilio ili kurejesha uhasheji mkuu
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Uhasheji wa ongezeko wa mtiririko, marejeo ya uhasheji mdogo wa kila kipande na muunganishaji wa mtiririko wa uhasheji mkuu:

```moonbit
// Uandishi wa kawaida wa mtiririko na toleo la kupanua (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Andika kwa mtiririko na kuzindua marejeo ya uhasheji mdogo kila kipande kinapofikia mpaka
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Tumia muunganishaji wa mtiririko kuingiza uhasheji mdogo kwa mpangilio ili kurejesha uhasheji mkuu
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Maelezo ya kiolesura

### Muhtasari wa msingi na hali za ufunguo

- `empty_hash()`: Hurudisha muhtasari wa kawaida wa BLAKE3 unaolingana na ingizo tupu
- `hash(data)`: Huhesabu muhtasari wa kawaida wa `BytesView`
- `hash_xof(data, out_len)`: Huzalisha muhtasari wenye toleo linalopanuka lenye urefu uliowekwa wa baiti
- `keyed_hash(key, data)`: Hutumia ufunguo kuhesabu BLAKE3-MAC
- `derive_key(context, key_material)`: Hutokanisha ufunguo kutokana na mstari wa muktadha wenye utenganishaji wa kikoa
- `hash_uint64_block(m0, ..., m15, block_len)`: Hukandamiza kipande kimoja kilichowekwa katika wasilaha za ujumbe bila kutenga nafasi, kisha hurudisha inta za biti 64 za mwanzo katika mpangilio wa little-endian

### Mitii ya vipande na muunganishaji sambamba

- `hash_with(data, on_block, block_size?)`: Hupitia data kwa ukubwa wa kipande ulio nguvu ya 2, hutoa `(offset, block_len, sub_hash)` ya kila kipande na kurejesha uhasheji mkuu
- `hash_blocks(data, block_size?)`: Hurudisha tupu ya `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: Huhesabu kando uhasheji mdogo wa kipande kimoja cha data kilichopangwa katika `offset` (weka `is_only = true` ikiwa urefu wa jumla haupitii ukubwa wa kipande)
- `merge_root(hashes)`: Hupanga uhasheji mdogo wa kila kipande uliopangwa na kuurejesha kuwa muhtasari mkuu kwa mara moja
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`; hupanga uhasheji mdogo kwa ongezeko katika mtiririko

### Ukokotoaji wa ongezeko wa mtiririko na vigezo

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: Hujenga aina mbalimbali za vikochea vya uhasheji vya mtiririko
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: Huongeza data ya `BytesView` kwa ongezeko, huchota muhtasari au hurejesha hali
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: Vigezo vya urefu wa kawaida
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`; hutoa mbinu ya `message()`

## Tathmini ya utendaji

${ ./bench.md }

Msimbo wa tathmini na skripti za kuchora michoro ziko katika [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
