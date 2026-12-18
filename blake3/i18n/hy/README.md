# blake3

BLAKE3՝ կրիպտոգրաֆիկ հաշվարկների և բաժանված Մերկլի ենատունների ստուգման գրադարան, որի ինտերֆեյսն ու վարքը համատեղելի են Rust [b3_tree](https://github.com/u220/b3_tree) սպեցիֆիկացիայի հետ։

Աջակցում է մեկանգամյա հեշավորում, հոսքային աստիճանական ամփոփագրեր, XOF-ի կամայական երկարությամբ ընդլայնված ելք, բանալային հաղորդագրության հավաստագրում, համատեքստային բանալու արտածում, յուրաքանչյուր բլոկի ենթահեշի հետադարձ կանչ և հոսքային բլոկավորման միաձուլում (`Merger`)։ Native թիրախում միացնում է ARMv8 NEON և x86_64 AVX-512F+BW / AVX2 ժամանակի ընթացքում տարածվող C-ընդլայնումներ, Wasm թիրախում՝ SIMD128 զուգահեռ սեղմում, իսկ Wasm-GC և JS թիրախներում՝ զրոյական հատկացման սկալյար գրանցիչների իրացում։

## Օգտագործման օրինակներ

Ներմուծել `moon.pkg`-ում՝

```moonbit
import {
  "anydb/api/blake3",
}
```

Ստանդարտ ամփոփագրերի, բանալային հեշերի և բլոկավորմամբ աստիճանական միաձուլման հաշվարկ․

```moonbit
// Ստանդարտ մեկանգամյա հաշիվ և սլայսի հաշիվ
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Բանալային հավաստագրում և համատեքստային բանալու արտածում
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Յուրաքանչյուր բլոկի ենթահեշի մեկանգամյա ելք՝ ընդհատումներից շարունակելու և բլոկավորման ստուգման համար
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Անկախ հաշվարկել շեղման դիրքում գտնվող մեկ տվյալային բլոկի ենթահեշը, ապա կարգով միաձուլել՝ վերականգնելով արմատային հեշը
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Հոսքային աստիճանական հեշավորում, յուրաքանչյուր բլոկի ենթահեշի հետադարձ կանչեր և հոսքային արմատային միաձուլում․

```moonbit
// Ստանդարտ հոսքային գրում և ընդլայնված ելք (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Հոսքային գրառում՝ բլոկների սահմաններին ենթահեշի հետադարձ կանչի գործարկմամբ
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Հոսքային միաձուլիչի միջոցով կարգով մուտքագրել ենթահեշերը՝ վերականգնելու արմատային հեշը
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Ինտերֆեյսի նկարագրություն

### Հիմնական ամփոփագրեր և բանալային ռեժիմներ

- `empty_hash()`․ վերադարձնում է դատարկ մուտքին համապատասխանող ստանդարտ BLAKE3 ամփոփագիրը
- `hash(data)`․ հաշվարկում է `BytesView`-ի ստանդարտ ամփոփագիրը
- `hash_xof(data, out_len)`․ ստեղծում է նշված բայթային երկարությամբ ընդլայնվող ելքի ամփոփագիր
- `keyed_hash(key, data)`․ բանալու միջոցով հաշվարկում է BLAKE3-MAC
- `derive_key(context, key_material)`․ տիրույթի տարանջատման համատեքստային տողի հիման վրա արտածում է բանալի
- `hash_uint64_block(m0, ..., m15, block_len)`․ հաղորդագրության գրանցիչներում տեղադրված մեկ բլոկի համար իրականացնում է զրոյական հատկացման սեղմում և վերադարձնում փոքր-էնդ կարգով առաջին 64 բիթանոց ամբողջ թիվը

### Բլոկավորման ենթատներ և զուգահեռ միաձուլում

- `hash_with(data, on_block, block_size?)`․ 2-ի աստիճանների բլոկային չափերով անցնում է տվյալների վրայով, ելքում տալիս յուրաքանչյուր `(offset, block_len, sub_hash)` և վերադարձնում արմատային հեշը
- `hash_blocks(data, block_size?)`․ վերադարձնում է `(root_hash, block_hashes)` տուփը
- `part_hash(offset, is_only, data, block_size?)`․ անկախ հաշվարկում է `offset`-ով հավասարեցված դիրքում մեկ բլոկի տվյալների ենթահեշը (ընդհանուր երկարությունը մեկ բլոկի չափից փոքր կամ հավասար լինելիս նշանակել `is_only = true`)
- `merge_root(hashes)`․ մեկանգամյա կարգով միաձուլում յուրաքանչյուր բլոկի ենթահեշերը՝ վերականգնելով արմատային ամփոփագիրը
- `Merger`․ `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`՝ ենթահեշերի հոսքային աստիճանական միաձուլում

### Հոսքային աճող հաշվարկ և հաստատուններ

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`․ տարբեր տեսակի հոսքային հեշավորիչների ստեղծում
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`․ աստիճանաբար ավելացնել `BytesView` տվյալներ, արտածել ամփոփագիր կամ վերականգնել վիճակը
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`․ ստանդարտ երկարությունների հաստատուններ
- `Blake3Error`․ `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`՝ ապահովում է `message()` մեթոդը

## Որակազդուի գնահատում

${ ./bench.md }

Գնահատման աղբյուր կոդը և գծապատկերների սկրիպտները տե՛ս [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench)։
