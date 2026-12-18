# blake3

BLAKE3 kriptografik hash və bloklanmış Merkle alt-ağac yoxlama kitabxanası, interfeys və davranış Rust [b3_tree](https://github.com/u220/b3_tree) spesifikasiyasına uyğun gəlir.

Bir dəfəlik hash, axın inkremental xülasə, XOF istənilən uzunluqda genişləndirilə bilən çıxış, açar mesaj autentiflikasiyası, kontekst açar törəməsi, hər blok üçün alt hash geri çağırması və axın bloklanmış birləşdirmə (`Merger`) dəstəyi; Native hədəflərində ARMv8 NEON və x86_64 AVX-512F+BW / AVX2 iş vaxtı paylanan C genişlənmələri, Wasm hədəflərində SIMD128 paralel sıxışdırma, Wasm-GC və JS hədəflərində sıfır təxsis skalyar reestr implementasiyası.

## İstifadə nümunələri

`moon.pkg` paketinə daxil edin:

```moonbit
import {
  "anydb/api/blake3",
}
```

Standart xülasə, açar hash və bloklanmış inkremental birləşdirməni hesablayın:

```moonbit
// Standart bir dəfəlik hash və dilim hash
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Açar autentiflikasiyası və kontekst açar törəməsi
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Hər blok üçün alt hash-i bir dəfəlik çıxararaq fasiləsiz davam etdirmə və blok yoxlaması üçün istifadə edin
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Ofsetdə tək məlumat bloğunun alt hash-ini müstəqil hesablayıb, ardıcıllıqla birləşdirərək kök hash-i bərpa edin
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Axın inkremental hash, hər blok üçün alt hash geri çağırması və axın kök birləşdirməsi:

```moonbit
// Standart axın yazma və genişləndirilən çıxış (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Axın yazma və blok sərhədində alt hash geri çağırmasını tetikləmək
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Axın birləşdiricisi ilə alt hash-ləri ardıcıllıqla push edərək kök hash-i bərpa edin
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Interfeys izahı

### Əsas xülasə və açar rejimi

- `empty_hash()`: Boş input üçün standart BLAKE3 xülasəsini qaytarır
- `hash(data)`: `BytesView` üçün standart xülasəni hesablayır
- `hash_xof(data, out_len)`: Sürətli bayt uzunluğunda genişləndirilə bilən çıxış xülasəsini yaradır
- `keyed_hash(key, data)`: Açar əsasən BLAKE3-MAC hesablayır
- `derive_key(context, key_material)`: Domen ayrılığı kontekst sətiri əsasında açar törədər
- `hash_uint64_block(m0, ..., m15, block_len)`: Mesaj reestrinə yüklənmiş tək blok üçün sıfır təxsis sıxışdırma icra edərək kiçik endian sırasına görə ön 64 bitlik tam ədədi qaytarır

### Bloklanmış alt-ağac və paralel birləşdirmə

- `hash_with(data, on_block, block_size?)`: 2-in qüvvətinə görə blok ölçüsü ilə hər blok üçün `(offset, block_len, sub_hash)`-ı çıxararaq kök hash-i qaytarır
- `hash_blocks(data, block_size?)`: `(root_hash, block_hashes)` koroteli qaytarır
- `part_hash(offset, is_only, data, block_size?)`: `offset` uyğunlaşma mövqeyində tək blok məlumatının alt hash-ini müstəqil hesablayır (ümumi uzunluq tək blokdan böyük olmadıqda `is_only = true` təyin edin)
- `merge_root(hashes)`: Ardıcıllıqla düzülən hər blok alt hash-lərini bir dəfəlik birləşdirərək kök xülasəsini bərpa edir
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` – axın inkremental alt hash birləşdirməsi

### Axın inkremental hesablamalar və sabitlər

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: Müxtəlif növlü axın hash edənlərini qurur
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: `BytesView` məlumatını inkremental əlavə etmək, xülasəni çıxarmaq və ya statusu sıfırlamaq
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: Standart uzunluq sabitləri
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, `message()` metodunu təqdim edir

## Performans qiymətləndirməsi

${ ./bench.md }

Qiymətləndirmə mənbə kodları və qrafik skriptləri [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench)-də mövcuddur.
