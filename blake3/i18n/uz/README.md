# blake3

BLAKE3 — kriptografik xeshlash va bo‘lakli Merkle subdaraxtlarini tekshirish kutubxonasi; interfeysi va xatti-harakati Rust [b3_tree](https://github.com/u220/b3_tree) specifikatsiyasi bilan mos keladi.

Bir martalik xeshlash, oqimli incremental xulosa, XOF ixtiyoriy uzunlikdagi kengaytirilgan chiqish, kalitli xabar autentifikatsiyasi, kontekst bo‘yicha kalitni hosil qilish, har bir bo‘lak subxeshi callback’i va oqimli bo‘laklarni birlashtirishni (`Merger`) qo‘llab-quvvatlaydi. Native maqsadlarida ARMv8 NEON hamda x86_64 AVX-512F+BW / AVX2 uchun ish vaqtida C kengaytmalarini taqsimlaydi; Wasm maqsadlarida SIMD128 parallel siqishni yoqadi; Wasm-GC va JS maqsadlarida nol ajratishli skalyar register amaliyoti ishlaydi.

## Foydalanish misollari

`moon.pkg` fayliga qo‘shish:

```moonbit
import {
  "anydb/api/blake3",
}
```

Standart xulosa, kalitli xesh va bo‘laklar bo‘yicha incremental birlashtirishni hisoblash:

```moonbit
// Standart bir martalik xesh va slice xesh
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Kalitli autentifikatsiya va kontekst kalitini hosil qilish
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Har bir bo‘lak subxeshini bir martalik chiqarish — uzilishdan davom ettirish va bo‘laklarni tekshirish uchun
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Ofsetdagi yagona ma’lumot bo‘lagining subxeshini alohida hisoblash, keyin tartib bilan birlashtirib ildiz xeshini tiklash
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Oqimli incremental xeshlash, har bir bo‘lak subxeshi callback’i va oqimli ildizni birlashtirish:

```moonbit
// Standart oqimli yozish va kengaytirilgan chiqish (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Oqim tarzida yozish va bo‘lak chegaralarida subxesh callback’ini ishga tushirish
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Oqimli birlashtirgich yordamida subxeshlarni tartib bilan kiritib, ildiz xeshini tiklash
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Interfeys tavsifi

### Asosiy xulosa va kalitli rejimlar

- `empty_hash()`: bo‘sh kirishga mos standart BLAKE3 xulosasini qaytaradi
- `hash(data)`: `BytesView` uchun standart xulosani hisoblaydi
- `hash_xof(data, out_len)`: belgilangan bayt uzunligidagi kengaytiriladigan chiqish xulosasini hosil qiladi
- `keyed_hash(key, data)`: kalit yordamida BLAKE3-MAC ni hisoblaydi
- `derive_key(context, key_material)`: domen ajratish kontekst satriga asoslanib kalitni hosil qiladi
- `hash_uint64_block(m0, ..., m15, block_len)`: xabar registerlariga joylangan yagona bo‘lakni nol ajratishsiz siqib, little-endian tartibdagi dastlabki 64 bit butun sonni qaytaradi

### Bo‘lakli subdaraxt va parallel birlashtirish

- `hash_with(data, on_block, block_size?)`: 2 darajasi bo‘lgan bo‘lak hajmi bo‘yicha har bir bo‘lakni `(offset, block_len, sub_hash)` ko‘rinishida chiqarib, ildiz xeshini qaytaradi
- `hash_blocks(data, block_size?)`: `(root_hash, block_hashes)` tuplini qaytaradi
- `part_hash(offset, is_only, data, block_size?)`: `offset` ga moslangan joydagi yagona bo‘lak ma’lumotining subxeshini alohida hisoblaydi (umumiy uzunlik bo‘lak hajmidan o‘shmasa, `is_only = true` qilinadi)
- `merge_root(hashes)`: tartiblangan bo‘lak subxeshlarini bir martalik birlashtirib, ildiz xulosasini tiklaydi
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` — subxeshlarni oqimli tarzda incremental birlashtiradi

### Oqimli incremental hisoblash va doimiylar

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: turli oqimli xeshlagichlarni yaratadi
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: `BytesView` ma’lumotlarini incremental qo‘shadi, xulosani olish yoki holatni qayta o‘rnatadi
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: standart uzunlik konstantalari
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength` — `message()` metodini taqdim etadi

## Ishlash samaradorligini baholash

${ ./bench.md }

Baholash uchun manba kodlari va grafik chizish skriptlari [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) da joylashgan.
