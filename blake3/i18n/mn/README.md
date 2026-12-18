# blake3

BLAKE3 криптографийн хэш болон блокоор хуваасан Мерклийн дэд модны шалгалтын сан; интерфейс, ажиллагаа нь Rust-ын [b3_tree](https://github.com/u220/b3_tree) спецификацтай нийцнэ.

Нэг удаагийн хэш, урсгалын нэмэлт дүгнэлт, XOF дурын урттай өргөтгөсөн гаралт, түлхүүртэй мессежийн баталгаажуулалт, контекстээс түлхүүр гарган авах, блок бүрийн дэд хэшний дуудлага болон урсгалын блокуудыг нэгтгэх (`Merger`) дэмжинэ. Native байршилд ARMv8 NEON болон x86_64 AVX-512F+BW / AVX2-ийн ажиллах үеийн тархалттай C өргөтгөлийг идэвхжүүлнэ; Wasm байршилд SIMD128-ын параллель шахалтыг идэвхжүүлнэ; Wasm-GC болон JS байршилд тэг хуваарилалтгүй скаляр регистрийн хэрэгжилтээр ажиллана.

## Хэрэглээний жишээ

`moon.pkg`-д оруулах:

```moonbit
import {
  "anydb/api/blake3",
}
```

Стандарт дүгнэлт, түлхүүртэй хэш болон блокоор нэмэлт нэгтгэл тооцоолох:

```moonbit
// Стандарт нэг удаагийн хэш болон хэсгийн хэш
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Түлхүүрийн баталгаажуулалт болон контекстийн түлхүүр гаргалт
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Блок бүрийн дэд хэшийг нэг удаад гаргана; тасалдсан газраас үргэлжлүүлэх болон блок тус бүрийг шалгахад ашиглана
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Офсет дээрх нэг өгөгдлийн блокийн дэд хэшийг тусад нь тооцоолж, дараа нь дарааллаар нэгтгэн уг хэшийг сэргээнэ
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Урсгалын нэмэлт хэш, блок бүрийн дэд хэшний дуудлага болон урсгалын уг хэшийг нэгтгэх:

```moonbit
// Стандарт урсгалын бичлэг ба өргөтгөсөн гаралт (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Урсгал байдлаар бичиж, блокны зааг дээр дэд хэшний дуудлагыг идэвхжүүлнэ
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Урсгалын нэгтгэгчийг ашиглан дэд хэшнүүдийг дарааллаар оруулж уг хэшийг сэргээнэ
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Интерфейсийн тайлбар

### Суурь хураангуй ба түлхүүрийн горим

- `empty_hash()`: Хоосон оролтод харгалзах стандарт BLAKE3 дүгнэлтийг буцаана
- `hash(data)`: `BytesView`-ийн стандарт дүгнэлтийг тооцоолно
- `hash_xof(data, out_len)`: Тодорхойлсон байтын урттай өргөтгөх боломжит гаралтын хураангуй үүсгэнэ
- `keyed_hash(key, data)`: Түлхүүр ашиглан BLAKE3-MAC тооцоолно
- `derive_key(context, key_material)`: Домэйн ялгах контекстийн тэмдэгт мөрөөс түлхүүр гарган авна
- `hash_uint64_block(m0, ..., m15, block_len)`: Мессежийн регистрүүдэд оруулсан нэг блокийг тэг хуваарилалтгүй шахаж, little-endian дараалалтай эхний 64 битийн тоог буцаана

### Блокоор хуваасан мод болон параллель нэгтгэл

- `hash_with(data, on_block, block_size?)`: 2-ын зэрэгтэй блокны хэмжээгээр давтан блок бүрийн `(offset, block_len, sub_hash)`-ыг гаргаж, уг хэшийг буцаана
- `hash_blocks(data, block_size?)`: `(root_hash, block_hashes)` хосыг буцаана
- `part_hash(offset, is_only, data, block_size?)`: `offset`-тэй нийцсэн байрлалд байгаа нэг блокийн өгөгдлийн дэд хэшийг тусад нь тооцоолно (нийт урт нь нэг блокоос ихгүй бол `is_only = true` гэж тохируулна)
- `merge_root(hashes)`: Дараалсан блок бүрийн дэд хэшнүүдийг нэг удаад нэгтгэн уг хэшийг сэргээнэ
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`; дэд хэшнүүдийг урсгалын нэмэлт байдлаар нэгтгэнэ

### Урсгалын нэмэлт тооцоолол ба тогтмолууд

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: Урсгалын төрөл бүрийн хэш хийгчийг байгуулна
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: `BytesView` өгөгдлийг нэмэлтээр нэмж, дүгнэлтийг гарган авах эсвэл төлөвийг дахин тохируулна
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: Стандарт уртын тогтмолууд
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`; `message()` аргыг санал болгоно

## Гүйцэтгэлийн үнэлгээ

${ ./bench.md }

Үнэлгээний эх код болон график зурах скриптүүд [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench)-д байна.
