# blake3

Leabharlann chriptiúil chun haisíomh a ríomh agus crann Mhurchail a fhíorú de réir bloic, a bhfuil comhéadan agus iompar comhoiriúnach le sainráiteas Rust [b3_tree](https://github.com/u220/b3_tree).

Tacaíonn sé le haisíomh aon-uaire, achoimre mhéadaitheach sruthaithe, aschur leathnaithe XOF ar fad aon fhad, fíorú teachtaireachta le heochair, díorthú eochair ón gcomhthéacs, glao ar ais ar fho-haisíomh gach bloic agus comhcheangal sruthaithe bloic (`Merger`); ar spriocanna Native, cuireann sé leathnúcháin C ar fáil agus í ag úsáid ARMv8 NEON agus x86_64 AVX-512F+BW / AVX2 ag am rite; ar spriocanna Wasm, cuireann sé comhbhrú comhthráthach SIMD128 ar fáil; ar spriocanna Wasm-GC agus JS, riteann sé cur síos cliste gan aon leithdháileadh agus le cláir-stórála scálaithe.

## Samplaí úsáide

Iolraigh isteach in `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Ríomh achoimre chaighdeánach, haisíomh le heochair agus comhcheangal méadaitheach de réir bloic:

```moonbit
// Hash aon-uaire caighdeánach agus hash sleamhnán
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Fíorú eochrach agus díorthú eochair comhthéacs
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Aschur fo-haisíomh gach bloic in aon phas amháin, le haghaidh athsheoladh ó phointe briste agus fíorú bloic
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Ríomh fo-haisíomh aon bhloic shonraigh ag an suíomh imoibrithe go neamhspleách, agus ansin comhcheangail iad in ord chun an haisíomh fréimhe a athchruthú
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Aoisíomh méadaitheach sruthaithe, glao ar ais ar fho-haisíomh gach bloic agus comhcheangal sruthaithe na fréimhe:

```moonbit
// Scríobh sruthaithe caighdeánach agus aschur leathnaithe (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Scríobh go sruthaithe agus spreag glao ar ais ar fho-haisíomh ag teorainneacha bloic
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Úsáid comhcheangálaí sruthaithe chun fo-haisíomhanna a chur isteach in ord agus an haisíomh fréimhe a athchruthú
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Míniú ar an gcomhéadan

### Achoimrí bunúsacha agus módanna eochrach

- `empty_hash()`: an haisíomh caighdeánach BLAKE3 a thagann le hionchur folamh a thabhairt ar ais
- `hash(data)`: an haisíomh caighdeánach do `BytesView` a ríomh
- `hash_xof(data, out_len)`：Gin achoimre aschur leathnaithe ar fhad bait ar leith
- `keyed_hash(key, data)`: BLAKE3-MAC a ríomh le heochair
- `derive_key(context, key_material)`: eochair a dhíorthú bunaithe ar shreang chomhthéacs le haghaidh scaradh réimsí
- `hash_uint64_block(m0, ..., m15, block_len)`: comhbhrú gan leithdháileadh a dhéanamh ar bhloc amháin atá suiteáilte i gcláir-stórála na teachtaireachta, agus na 64 bhit tosaigh i bhfoirm shlánuimhreacha lill-endian a thabhairt ar ais

### Crainn bhloic agus comhcheangal comhthráthach

- `hash_with(data, on_block, block_size?)`: dul thar na bloic de réir méideanna atá ina gcumhachtaí de 2, aschur `(offset, block_len, sub_hash)` do gach bloc, agus an haisíomh fréimhe a thabhairt ar ais
- `hash_blocks(data, block_size?)`: an t-ainmheas `(root_hash, block_hashes)` a thabhairt ar ais
- `part_hash(offset, is_only, data, block_size?)`: fo-haisíomh aon bhloic shonraigh atá comhthreoraithe ag `offset` a ríomh go neamhspleách (socróigh `is_only = true` mura sáraíonn fad iomlán an tsonraigh méid aon bhloic)
- `merge_root(hashes)`: fo-haisíomhanna ordaithe gach bloic a chomhcheangal in aon phas amháin chun an haisíomh fréimhe a athchruthú
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` — comhcheangal méadaitheach sruthaithe fo-haisíomhanna

### Ríomh méadaitheach sruthaithe agus tairisigh

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: cineálacha éagsúla aiséadair sruthaithe a chruthú
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: sonraí `BytesView` a chur leis go méadaitheach, an haisíomh a bhaint amach nó an staid a athshocrú
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: tairisigh do na caighdeáin fhad
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, agus modh `message()` ar fáil

## Meastóireacht ar fheidhmíocht

${ ./bench.md }

Faightear an foinse tástála agus na scriptí líníochta in [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
