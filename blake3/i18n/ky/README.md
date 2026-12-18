# blake3

BLAKE3 криптографиялык хэш жана блоктар боюнча Меркель алтын тамыр текшерүү китепканасы, интерфейс жана жүрүм-туруму Rust [b3_tree](https://github.com/u220/b3_tree) спецификациясына шайкеш.

Бир жолку хэш, агымдуу инкременттик дайджест, XOF каалаган узундуктагы кеңейтилген чыгуу, ачкыч менен билдирүүнү ырастоо, контексттен ачкычту чыгаруу, ар бир блок үчүн атайын хэш колдоосу жана агымдуу блоктарды бириктирүү (`Merger`) колдоочу; Натив максатында ARMv8 NEON жана x86_64 AVX-512F+BW / AVX2 иштеп жаткан учурда жөнөтүү C кеңейтүүсүн иштетет, Wasm максатында SIMD128 параллельдик кысыу иштетет, Wasm-GC жана JS максаттарында нөл бөлүштүрүү скалярдык регистр иштелими иштейт.

## Колдонуу мисалдары

`moon.pkg` файлына киргизиңиз:

```moonbit
import {
  "anydb/api/blake3",
}
```

Стандарттуу дайджест, ачкычтуу хэш жана блок боюнча инкременттик бириктирүүнү эсептөө:

```moonbit
// Стандарттык бир жолку хэштөө жана слайс-хэштөө
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Ачкычтуу тастыктоо жана контексттик ачкыч чыгаруу
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Ар бир блок үчүн атайын хэшти бир жол менен чыгарат, үзгүлтүк калтырма өткөрүү жана блок текшерүү үчүн
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Офсет жериндеги жалгыз маалымат блогуна атайын хэшти өз алдынча эсептеп, катары менен бириктирип тамыр хэшти калыбына келтирет
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Агымдуу инкременттик хэш, блок боюнча атайын хэш колдоосу жана агымдуу тамыр бириктирүү:

```moonbit
// стандарттуу агымдык жазуу жана кеңейтилген чыгарылыш (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Агымдуу жазуу жана блок чек араларында атайын хэш колдоосун иштетет
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Агымдуу бириктирүүчү аркылуу атайын хештерди катары менен иттерип тамыр хэшти калыбына келтирет
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Интерфейс түшүндүрмөсү

### Базалык дайджест жана ачкыч режими

- `empty_hash()`: бош кирүү үчүн стандарттуу BLAKE3 дайджестин кайтарат
- `hash(data)`: `BytesView` үчүн стандарттуу дайджестти эсептейт
- `hash_xof(data, out_len)`: көрсөтүлгөн байт узундуктагы кеңейтилүүчү чыгарылыш дайджестин түзөт
- `keyed_hash(key, data)`: ачкыч колдонуу менен BLAKE3-MAC эсептейт
- `derive_key(context, key_material)`: домен ажыратуу контексттик сабы аркылуу ачкычту чыгарат
- `hash_uint64_block(m0, ..., m15, block_len)`: билдирүү регистрлерине жүктөлгөн жалгыз блоко нөл бөлүштүрүү кысыууну иштетип, кичинекей акырдагы алгачкы 64 биттик бүтүн санды кайтарат

### Блок алтын тамыр жана параллельдик бириктирүү

- `hash_with(data, on_block, block_size?)`: 2нин даражасы болгон блок өлчөмү боюнча катары менен ар бир блоко `(offset, block_len, sub_hash)` чыгарат жана тамыр хэшти кайтарат
- `hash_blocks(data, block_size?)`: `(root_hash, block_hashes)` кортежин кайтарат
- `part_hash(offset, is_only, data, block_size?)`: `offset` жетектүү ордундагы жалгыз блок маалыматына атайын хэшти өз алдынча эсептейт (жалпы узундук жалгыз блокту ашпаса `is_only = true` коюлат)
- `merge_root(hashes)`: катардагы блок атайын хештерин бир жол менен бириктирип тамыр дайджестин калыбына келтирет
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`, агымдуу инкременттик атайын хештерди бириктирүү

### Агымдык инкременталдык эсептөө жана константалар

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: ар кандай агымдуу хэшери куруу
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: инкременттик `BytesView` маалымат кошуу, дайджест алуу же абалды кайра баштоо
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: стандарттуу узундук константалары
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, `message()` ыкмасын берет

## Өндүрүмдүүлүктү баалоо

${ ./bench.md }

Өлчөө булак коду жана график скриптери үчүн [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) караңыз.
