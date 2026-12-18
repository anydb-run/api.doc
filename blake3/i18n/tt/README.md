# blake3

BLAKE3 криптографик хэшлау һәм блокланган Меркл агачы субагачларын тикшерү китапханәсе; интерфейсы һәм эшләү рәвеше Rust [b3_tree](https://github.com/u220/b3_tree) спецификациясе белән ярашлы.

Бер тапкыр хэшлауны, агымлы инкременталь йомгакны, XOF теләсә нинди озынлыктагы киңәйтелгән чыгармасын, ачклы белән хәбәр аутентификациясен, контекст ачлысыннан ачлык чыгаруны, һәр блок субхэшы өчен кире элемтәне һәм агымлы блокларны берләштерүне (`Merger`) хуплый. Native максатларында ARMv8 NEON һәм x86_64 AVX-512F+BW / AVX2 вакытта эшләү таратуы өчен C киңәйтмәләрен активлаштыра; Wasm максатларында SIMD128 параллель кысуын активлаштыра; Wasm-GC һәм JS максатларында нуль бүленешле скаляр терезәләр реализациясендә эшли.

## Куллану мисаллары

`moon.pkg` файлына кертегез：

```moonbit
import {
  "anydb/api/blake3",
}
```

Стандарт йомгакны, ачлы хэшне һәм блоклар буенча инкременталь берләштерүне исәпләү:

```moonbit
// Стандарт бер тапкыр хэшлау һәм слайс-хэш
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Ачкычлы аутентификация һәм контекст ачкычын чыгару
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Блокларның һәрбер субхэшын бер тапкыр чыгару — өзеклектән дәвам итү һәм блокларны тикшерү өчен
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Күчермә урынындагы бер мәгълүмат блогының субхэшын аерым исәпләү, аннары тамыр хэшне тәртип белән берләштереп торгызу
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Агымлы инкременталь хэшлау, һәр блок субхэшы өчен кире элемтә һәм агымлы тамырны берләштерү:

```moonbit
// Стандарт агымлы язу һәм киңәйтелгән чыгарылыш (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Агымлы рәвештә язу һәм блок чикләрендә субхэш кире элемтәсен эшкәртү
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Агымлы берләштергеч ярдәмендә субхэшларны тәртип белән өстәп, тамыр хэшне торгызу
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Интерфейс аңлатмасы

### Нигез хушамәт һәм ачкыч режимнары

- `empty_hash()`: буш керешкә туры килгән стандарт BLAKE3 йомгагын кайтара
- `hash(data)`: `BytesView` өчен стандарт йомгакны исәпли
- `hash_xof(data, out_len)`: билгеләнгән байт озынлыгындагы киңәйтелгән чыгарылыш хушамәтен тудыра
- `keyed_hash(key, data)`: ачлык кулланып BLAKE3-MAC исәпли
- `derive_key(context, key_material)`: доменнан аеру контексты юллары нигезендә ачлык чыгара
- `hash_uint64_block(m0, ..., m15, block_len)`: хәбәр терезәләренә урнаштырылган бер блокны нуль бүленешсез кыса һәм кече эндриан тәртибендәге беренче 64 битлы бөтен санны кайтара

### Блокланган субагачлар һәм параллель берләштерү

- `hash_with(data, on_block, block_size?)`: 2 нче дәрәҗәгә тигез блок үлчәмендә йөреп, һәр блок өчен `(offset, block_len, sub_hash)` чыгара һәм тамыр хэшне кайтара
- `hash_blocks(data, block_size?)`: `(root_hash, block_hashes)` кортежын кайтара
- `part_hash(offset, is_only, data, block_size?)`: `offset` белән тигезләнгән урындагы бер блок мәгълүматының субхэшын аерым исәпли (гомуми озынлык бер блок озынлыгыннан артмаса, `is_only = true` итеп билгеләргә)
- `merge_root(hashes)`: тәртипкә китерелгән һәр блок субхэшларын бер тапкыр берләштереп, тамыр йомгагын торгыза
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` — субхэшларны агымлы рәвештә инкременталь берләштерә

### Агымлы инкременталь исәпләүләр һәм константалар

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: төрле агымлы хэшлагычларны төзи
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: `BytesView` мәгълүматларын инкременталь өсти, йомгакны чыгара яки хәлне яңадан башлый
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: стандарт озынлык константалары
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength` — `message()` ысулын тәкъдим итә

## Җитештерүчәнлекне бәяләү

${ ./bench.md }

Бәяләү чыганак коды һәм графиклар язу скрипты [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) бүлегендә.
