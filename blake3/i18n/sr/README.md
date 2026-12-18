# blake3

BLAKE3 библиотека за криптографско хеширање и проверу Мерклових подстабара по блоковима; интерфејс и понашање компатибилни су са Rust спецификацијом [b3_tree](https://github.com/u220/b3_tree).

Подржава једнократно хеширање, инкременталне резимее у токовима, XOF излазе произвољне дужине, аутентификацију порука кључем, извођење кључева из контекста, повратне позиве за подхеширање сваког блока и токовито спајање блокова (`Merger`). За Native циљеве омогућава ARMv8 NEON и x86_64 AVX-512F+BW / AVX2, при чему се C проширења расподељују у време извршавања; за Wasm циљеве омогућава паралелну компресију помоћу SIMD128, док се за Wasm-GC и JS циљеве извршава имплементација без алокација, искључиво са скаларним регистрима.

## Примери употребе

Увести у `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Израчунавање стандардних резимеа, хеширање са кључем и инкрементално спајање по блоковима:

```moonbit
// Стандардно једнократно хешовање и хешовање исечка
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Аутентификација кључем и извођење кључа из контекста
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Једнократно излаже подхеширање сваког блока, за наставак прекинутог преноса и проверу блокова
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Самостално израчунава подхеширање једног блока на задатој позицији, а затим га уређено спаја како би обновило коренски хеш
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Токовито инкрементално хеширање, повратни позиви за подхеширање сваког блока и токовито спајање у коренски хеш:

```moonbit
// Стандардно стримно уписивање и проширени излаз (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Ток писе податак и по граници блока покреће повратни позив за подхеширање
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Користи токовити спајач да редом убацује подхеширања и обнови коренски хеш
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Опис интерфејса

### Основни резимеи и режими са кључем

- `empty_hash()`: враћа стандардни BLAKE3 резиме за празан улаз
- `hash(data)`: израчунава стандардни резиме за `BytesView`
- `hash_xof(data, out_len)`: генерише проширени излазни резиме задате дужине у бајтовима
- `keyed_hash(key, data)`: израчунава BLAKE3-MAC помоћу кључа
- `derive_key(context, key_material)`: изводи кључ на основу контекстуалне строке за одвајање домена
- `hash_uint64_block(m0, ..., m15, block_len)`: врши компресију без алокација на једном блоку утовареном у регистре поруке и враћа првих 64 бита у малендјанском поретку

### Подстабла по блоковима и паралелно спајање

- `hash_with(data, on_block, block_size?)`: прелази податке по величинама блокова које су степени двојке, излаже сваки блок као `(offset, block_len, sub_hash)` и враћа коренски хеш
- `hash_blocks(data, block_size?)`: враћа кортеж `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: самостално израчунава подхеширање једног блока података поравнатог на позицији `offset` (када укупна дужина не прелази величину блока, поставити `is_only = true`)
- `merge_root(hashes)`: једнократно спаја уређена подхеширања свих блокова и обнавља коренски резиме
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`, за токовито инкрементално спајање подхеширања

### Инкрементално израчунавање при стримовању и константе

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: конструишу различите врсте токовитих хашера
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: инкрементално додају податке типа `BytesView`, извлаче резиме или ресетују стање
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: константе стандардних дужина
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength` — poseduju metod `message()`

## Оцена перформанси

${ ./bench.md }

Izvorni kod za ocenu i skripte za crtanje grafika nalaze se u [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
