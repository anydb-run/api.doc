# blake3

BLAKE3 — китоби криптографӣ барои хешкунии ва санҷиши дарахтҳои зерии Меркл бо блокҳо, ки интерфейсу рафтораш бо спецификацияи Rust [b3_tree](https://github.com/u220/b3_tree) мувофиқ аст.

Хешкунии якбора, хулосаи иловагии ҷараёнӣ, баромади тасодуфии дарозии иловагӣ (XOF), тасдиқи паём бо калид, ҳосил кардани калид аз контекст, баргардондани хешҳои зерии ҳар блок ва муттаҳидкунии ҷараёнии блокҳо (`Merger`) дастгирӣ мешавад; дар ҳадафи Native тавсеаҳои C бо ARMv8 NEON ва x86_64 AVX-512F+BW / AVX2 дар вақти иҷро тақсим мешаванд, дар ҳадафи Wasm фишурдани ҳамзамони SIMD128 фаъол карда мешавад, дар ҳадафҳои Wasm-GC ва JS иҷрои бе тақсимоти иловагӣ бо регистрҳои скалярӣ амалӣ мегардад.

## Мисоли истифода

Дар `moon.pkg` ворид кунед:

```moonbit
import {
  "anydb/api/blake3",
}
```

Ҳисоб кардани хулосаи стандартӣ, хеш бо калид ва муттаҳидкунии иловагӣ аз рӯйи блокҳо:

```moonbit
// Хешкунии якбораи стандартӣ ва хешкунии тасмаҳо
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Тасдиқ бо калид ва ҳосил кардани калид аз контекст
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Барои идомаи интиқол аз нуқтаи қатъ ва санҷиши блокҳо хешҳои зерии ҳар блокро якбора баровардан
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Хешҳои зерии як блок дар ҷойгиршии офсетро мустақилона ҳисоб карда, сипас онҳоро ба тартиб муттаҳид намуда, хешро барқарор кардан
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Хешкунии иловагии ҷараёнӣ, баргардондани хешҳои зерии ҳар блок ва муттаҳидкунии ҷараёнии хеш:

```moonbit
// Навиштани равонии стандартӣ ва баромади тавсеаёфта (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Навиштани ҷараёнӣ ва баъди расидан ба ҳудуди блок баргардондани хешҳои зерӣ
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Бо истифода аз муттаҳидкунандаи ҷараёнӣ хешҳои зериро ба тартиб ворид карда, хешро барқарор намудан
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Шарҳи интерфейс

### Ҷамъбасти асосӣ ва реҷаҳои калидӣ

- `empty_hash()`: хулосаи стандартии BLAKE3-ро барои вуруди холӣ бармегардонад
- `hash(data)`: хулосаи стандартииро барои `BytesView` ҳисоб мекунад
- `hash_xof(data, out_len)`: хешкунии тавсеаёфтаи баромадро бо дарозии муайяни байтӣ тавлид мекунад
- `keyed_hash(key, data)`: бо истифода аз калид BLAKE3-MAC-ро ҳисоб мекунад
- `derive_key(context, key_material)`: калидро дар асоси сатри контекстии ҷудокунии домени ҳосил мекунад
- `hash_uint64_block(m0, ..., m15, block_len)`: фишурдани бе тақсимоти иловагиро барои як блоки дар регистрҳои паём ҷойгиршуда анҷом дода, 64 бити аввалро бо тартиби little-endian бармегардонад

### Дарахтҳои зерии блокӣ ва муттаҳидкунии ҳамзамон

- `hash_with(data, on_block, block_size?)`: бо андозаи блок, ки қувваи 2 аст, ҳар як блокро гузаронда, `(offset, block_len, sub_hash)`-ро бароварда, хешро бармегардонад
- `hash_blocks(data, block_size?)`: ҷуфти `(root_hash, block_hashes)`-ро бармегардонад
- `part_hash(offset, is_only, data, block_size?)`: хешҳои зерии як блок дар ҷойи `offset`-и мувофиқшударо мустақилона ҳисоб мекунад (агар дарозии умумӣ аз андозаи як блок зиёд набошад, `is_only = true` гузоред)
- `merge_root(hashes)`: хешҳои зерии ҳар блокро, ки ба тартиб ҷойгир шудаанд, якбора муттаҳид карда, хулосаи решагиро барқарор мекунад
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` — барои муттаҳидкунии иловагии ҷараёнии хешҳои зерӣ

### Ҳисобкунии иловагии равонӣ ва доимӣ

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: навъҳои гуногуни хешкунакҳои ҷараёнӣ месозанд
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: додаҳои `BytesView`-ро иловагӣ ворид мекунанд, хулосаро мебароранд ё ҳолатро сифр мекунанд
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: константаҳои андозаҳои стандартӣ
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength` — усули `message()`-ро пешниҳод мекунад

## Арзёбии иҷро

${ ./bench.md }

Манбаи санҷишҳо ва скриптҳои тасвирбардорӣ дар [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) ҷойгиранд.
