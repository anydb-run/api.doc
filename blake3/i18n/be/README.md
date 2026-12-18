# blake3

Бібліятэка крыптаграфічнага хэшавання і праверкі паддрэваў Мэркуля па блоках, інтэрфейс і паводзіны сумяшчальныя са спецыфікацыяй Rust [b3_tree](https://github.com/u220/b3_tree).

Падтрымлівае аднаразовае хэшаванне, паточнае інкрэментальнае завяраванне, XOF-выхад любой даўжыні, аўтэнтыфікацыю паведамленняў з ключом, вытвор ключоў па кантэксце, зваротныя выклікі для падхэшаў блокаў і паточнае аб'яднанне блокаў (`Merger`). Для мэт Native актывуюцца C-пашырэнні з ARMv8 NEON і x86_64 AVX-512F+BW / AVX2 з дыспачынгаваннем падчас выканання; для мэт Wasm актывуецца паралельнае сцісканне SIMD128; для мэт Wasm-GC і JS выкарыстоўваецца скалярная рэгістрная рэалізацыя без выдзялення памяці.

## Прыклады выкарыстання

Падключыць у `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Вылічэнне стандартнай зводкі, хэша з ключом і інкрэментальнае аб'яднанне па блоках:

```moonbit
// Стандартнае аднаразовае хэшаванне і хэшаванне зрэзаў
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Ключавая аўтэнтыфікацыя і вывад ключа з кантэксту
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Аднаразова вывесці падхэшы ўсіх блокаў, выкарыстоўваецца для працягу пасля перапынку і праверкі блокаў
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Незалежна вылічыць падхэш аднаго блока даных па зрушэнні, а затым упарадкавана аб'яднаць і аднавіць корань
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Паточнае інкрэментальнае хэшаванне, зваротныя выклікі для падхэшаў блокаў і паточнае аб'яднанне ў корань:

```moonbit
// Стандартная патокавая запіс і паўналежасны выхад (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Паточна запісваць даныя і спрацоўваць зваротны выклік падхэша на мяжах блокаў
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Выкарыстоўваць паточны аб'яднальнік для паслядоўнага ўстаўлення падхэшаў і аднаўлення кораня
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Апісанне інтэрфейса

### Базавыя здымкі і рэжымы з ключом

- `empty_hash()`: вяртае стандартную зводку BLAKE3 для пустых зыходных даных
- `hash(data)`: вылічвае стандартную зводку для `BytesView`
- `hash_xof(data, out_len)`: генеруе здымак з расшыральным выхадам зададзенай даўжыні ў байтах
- `keyed_hash(key, data)`: вылічвае BLAKE3-MAC з выкарыстаннем ключа
- `derive_key(context, key_material)`: выводзіць ключ на аснове радка кантэксту з падзелам на домены
- `hash_uint64_block(m0, ..., m15, block_len)`: выконвае сцісканне без выдзялення памяці для аднаго блока, загружанага ў рэгістры паведамлення, і вяртае першыя 64 біты ў парадку малога endian

### Паддрэвы па блоках і паралельнае аб'яднанне

- `hash_with(data, on_block, block_size?)`: праходзіць па блоках з памерам, роўным ступені двойкі, выводзіць для кожнага блока `(offset, block_len, sub_hash)` і вяртае корань
- `hash_blocks(data, block_size?)`: вяртае кортеж `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: незалежна вылічвае падхэш аднаго блока даных, выраўненага па `offset` (калі агульная даўжыня не перавышае памеру блока, усталяваць `is_only = true`)
- `merge_root(hashes)`: аднаразова аб'ядноўвае ўпарадкаваныя падхэшы блокаў і аднаўляе кораневую зводку
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` — паточнае інкрэментальнае аб'яднанне падхэшаў

### Патокавае інкрэментальнае вылічэнне і канстанты

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: ствараюць розныя віды патокавых хэшавальнікаў
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: пакрокава дадае даныя `BytesView`, атрымлівае давод або сцёрае стан
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: стандартныя канстанты даўжыні
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, мае метад `message()`

## Ацэнка прадукцыйнасці

${ ./bench.md }

Крынічны код для ацэнкі і сцэнарыі пабудовы графікаў: [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
