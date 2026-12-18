# blake3

បណ្តាញកូដហាសគ្រីបតូក្រាហ្វិក BLAKE3 និងការផ្ទៀងផ្ទាត់ដើមមេគល់រងតាមបំណែក ដែលចំណុចប្រទាក់ និងឥរិយាបថស្របគ្នានឹងស្តង់ដារ Rust [b3_tree](https://github.com/u220/b3_tree)។

គាំទ្រការធ្វើហាសម្តង ការសង្កេតមើលសេសសន្សំបន្ថែមតាមស្ទ្រីម ទិន្នផល XOF ដែលអាចពង្រីកតាមប្រវែងគេចង់បាន ការផ្ទៀងផ្ទាត់សារដោយប្រើសោក្លិក ការបង្កើតសោក្លិកពីបរិបទ ការហៅត្រឡប់ហាសរងនៃបំណែកនីមួយៗ និងការរួមបំណែកតាមស្ទ្រីម (`Merger`)។ សម្រាប់គោលដៅ Native បើកប្រើការពង្រីក C ដែលចែកចាយនៅពេលដំណើរការនឹង ARMv8 NEON និង x86_64 AVX-512F+BW / AVX2 សម្រាប់គោលដៅ Wasm បើកប្រើការបង្ហាប់ស្របគ្នា SIMD128 និងសម្រាប់គោលដៅ Wasm-GC និង JS ដំណើរការការអនុវត្តរ៉េជីស្ទ័រស្កាលែរដែលមិនបង្កការចំណាយអាឡូកកម្ម។

## ឧទាហរណ៍ប្រើប្រាស់

នាំចូលនៅក្នុង `moon.pkg`៖

```moonbit
import {
  "anydb/api/blake3",
}
```

គណនាសេសសន្សំស្តង់ដារ ហាសដែលប្រើសោក្លិក និងការរួមបន្ថែមតាមបំណែក៖

```moonbit
// ការហាស់ម្តងតែមួយស្តង់ដារ និងហាស់ផ្នែកទិន្នន័យ
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// ការផ្ទៀងផ្ទាត់ដោយសោ និងការទាញសោពីបរិបទ
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// បញ្ចេញហាសរងនៃបំណែកនីមួយៗក្នុងម្តង ដើម្បីបន្តការផ្ទេរពីចំណុចផ្អាក និងការផ្ទៀងផ្ទាត់បំណែក
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// គណនាហាសរងរបស់បំណែកទិន្នន័យតែមួយនៅទីតាំងអូហ្វសេតដោយឡែក រួចរួមវាតាមលំដាប់ដើម្បីស្តារហាសឫសឡើងវិញ
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

ការធ្វើហាសបន្ថែមតាមស្ទ្រីម ការហៅត្រឡប់ហាសរងនៃបំណែកនីមួយៗ និងការរួមឫសតាមស្ទ្រីម៖

```moonbit
// ការសរសេរតាមស្ទ្រីមស្តង់ដារ និងទិន្នផលពង្រីក (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// សរសេរតាមស្ទ្រីម និងជំរុញការហៅត្រឡប់ហាសរងនៅពេលឈានដល់ព្រំដែនបំណែក
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// ប្រើឧបករណ៍រួមតាមស្ទ្រីមដើម្បីបញ្ចូលហាសរងតាមលំដាប់ និងស្តារហាសឫសឡើងវិញ
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## ការពិពណ៌នាចំណុចប្រទាក់

### សង្ខេបមូលដ្ឋាន និងរបៀបប្រើសោ

- `empty_hash()`៖ បង្ហាញសេសសន្សំ BLAKE3 ស្តង់ដារសម្រាប់ទិន្នន័យទទេ
- `hash(data)`៖ គណនាសេសសន្សំស្តង់ដាររបស់ `BytesView`
- `hash_xof(data, out_len)`៖ បង្កើតសង្ខេបទិន្នផលពង្រីកបានដែលមានប្រវែងអូក្តេតតាមកំណត់
- `keyed_hash(key, data)`៖ ប្រើសោក្លិកដើម្បីគណនា BLAKE3-MAC
- `derive_key(context, key_material)`៖ បង្កើតសោក្លិកដោយផ្អែកលើខ្សែអក្សរបរិបទសម្រាប់ការបំបែកដែន
- `hash_uint64_block(m0, ..., m15, block_len)`៖ ធ្វើការបង្ហាប់ដោយមិនបង្កការចំណាយអាឡូកកម្មលើបំណែកតែមួយដែលត្រូវបានដាក់ក្នុងរ៉េជីស្ទ័រសារ ហើយបង្ហាញចំនួនគឺត 64 ប៊ីតដំបូងក្នុងលំដាប់ little-endian

### ដើមមេគល់រងតាមបំណែក និងការរួមស្របគ្នា

- `hash_with(data, on_block, block_size?)`៖ ធ្វើដំណើរកាត់ទិន្នន័យតាមទំហំបំណែកដែលជាអំណាចនៃ 2 ដោយបញ្ចេញ `(offset, block_len, sub_hash)` សម្រាប់បំណែកនីមួយៗ និងបង្ហាញហាសឫស
- `hash_blocks(data, block_size?)`៖ បង្ហាញទុបុល `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`៖ គណនាហាសរងរបស់បំណែកទិន្នន័យតែមួយដែលស្របនឹងទីតាំង `offset` ដោយឡែក (បើប្រវែងសរុបមិនលើសទំហំបំណែកតែមួយ សូមកំណត់ `is_only = true`)
- `merge_root(hashes)`៖ រួមហាសរងនៃបំណែកនីមួយៗដែលរៀបតាមលំដាប់ក្នុងម្តងតែមួយ ដើម្បីស្តារសេសសន្សំឫសឡើងវិញ
- `Merger`៖ `Merger()`、`push(sub_hash)`、`finalize()`、`reset()`、`count()`、`is_empty()` សម្រាប់រួមហាសរងតាមស្ទ្រីមនិងបន្ថែមជាបន្តបន្ទាប់

### ការគណនាបន្ថែមតាមស្ទ្រីម និងថេរ

- `Hasher(block_size?)`、`Hasher::keyed(key, block_size?)`、`Hasher::derive_key(context, block_size?)`、`Hasher::with_callback(on_block, block_size?)`៖ បង្កើតឧបករណ៍ធ្វើហាសតាមស្ទ្រីមប្រភេទផ្សេងៗ
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`៖ បន្ថែមទិន្នន័យ `BytesView` ជាបន្តបន្ទាប់ ដកសេសសន្សំ ឬកំណត់ស្ថានភាពឡើងវិញ
- `OUT_LEN`、`KEY_LEN`、`CHUNK_LEN`、`MIN_SIZE`៖ ថេរប្រវែងស្តង់ដារ
- `Blake3Error`៖ `InvalidBlockSize`、`InvalidOffset`、`InvalidLength` ដែលមានវិធីសាស្ត្រ `message()`

## ការវាយតម្លៃប្រសិទ្ធភាព

${ ./bench.md }

មើលកូដប្រមូលព័ត៌មាន និងស្គ្រីបគូរក្រាបនៅ [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench)។
