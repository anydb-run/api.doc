# blake3

BLAKE3 ເປັນຫ້ອງປະມວນຜົນຄຣິບໂຕ ແລະຫ້ອງການກວດສອບຕົ້ນໄມ້ Merkle ແບບແບ່ງກ້ອນ, ໂດຍມີອິນເຕີເຟດ ແລະພຶດຕິກຳທີ່ສອດຄ່ອງກັບມາດຕະຖານ [b3_tree](https://github.com/u220/b3_tree) ຂອງ Rust.

ສະໜັບສະໜູນການຫາຮາຊ໌ແບບເທື່ອດຽວ, ສະຫຼຸບແບບເພີ່ມ

## ຕົວຢ່າງການໃຊ້

ນຳເຂົ້າໃນ `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

ຄຳນວນຄ່າສະຫຼຸບມາດຕະຖານ, ຄ່າແຮຊກະແຈ ແລະ ການລວມເຂົ້າແບບເພີ່ມເຕີມຕາມກ້ອນ:

```moonbit
// ຄ່າແຮຊມາດຕະຖານແບບເທື່ອດຽວ ແລະ ຄ່າແຮຊແບບຕັດສ່ວນ
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// ການຢັ້ງຢືນດ້ວຍກະແຈ ແລະ ການສ້າງກະແຈຈາກບໍລິບົດ
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// ສົ່ງອອກຄ່າແຮຊຍ່ອຍຂອງແຕ່ລະກ້ອນເທື່ອດຽວ ເພື່ອໃຊ້ການສົ່ງຕໍ່ຈາກຈຸດຂັດ ແລະ ການກວດສອບແບບກ້ອນ
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// ຄຳນວນຄ່າແຮຊຍ່ອຍຂອງກ້ອນຂໍ້ມູນດຽວຢູ່ຕຳແໜ່ງຂ້າມ ແບບເອກະລາດ ແລ້ວລວມຕາມລຳດັບເພື່ອສ້າງຄ່າແຮຊຮາກຄືນ
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

ຄ່າແຮຊແບບເພີ່ມເຕີມດ້ວຍສະໄຕຣມ, ການເອີ້ນກັບຄ່າແຮຊຍ່ອຍຂອງແຕ່ລະກ້ອນ ແລະ ການລວມຄ່າແຮຊຮາກແບບສະໄຕຣມ:

```moonbit
// ການຂຽນແບບສະໄຕຣມມາດຕະຖານ ແລະ ການສົ່ງອອກແບບຂະຫຍາຍ (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// ຂຽນແບບສະໄຕຣມ ແລະ ກະຕຸ້ນການເອີ້ນກັບຄ່າແຮຊຍ່ອຍເມື່ອຮອດຂອບເຂດກ້ອນ
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// ໃຊ້ຕົວລວມແບບສະໄຕຣມ ເພື່ອດັນຄ່າແຮຊຍ່ອຍເຂົ້າຕາມລຳດັບ ເພື່ອສ້າງຄ່າແຮຊຮາກຄືນ
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## ຄຳອະທິບາຍອິນເຕີເຟດ

### ຄ່າສະຫຼຸບພື້ນຖານ ແລະ ໂໝດກະແຈ

- `empty_hash()`: ສົ່ງຄືນຄ່າສະຫຼຸບ BLAKE3 ມາດຕະຖານສຳລັບຂໍ້ມູນເຂົ້າຫວ່າງ
- `hash(data)`: ຄຳນວນຄ່າສະຫຼຸບມາດຕະຖານຂອງ `BytesView`
- `hash_xof(data, out_len)`: ສ້າງຄ່າສະຫຼຸບແບບສົ່ງອອກທີ່ຂະຫຍາຍໄດ້ຕາມຄວາມຍາວເປັນໄບຕ໌ທີ່ກຳນົດ
- `keyed_hash(key, data)`: ໃຊ້ກະແຈຄຳນວນ BLAKE3-MAC
- `derive_key(context, key_material)`: ສ້າງກະແຈໂດຍອີງໃສ່ສາຍຕົວອັກສອນບໍລິບົດທີ່ແຍກເຂດ
- `hash_uint64_block(m0, ..., m15, block_len)`: ກົດດັນກ້ອນດຽວທີ່ຈັດເກັບໃນຣີຈິສເຕີຂໍ້ຄວາມໂດຍບໍ່ຈັດສັນໜ່ວຍຄວາມຈຳ ແລະ ສົ່ງຄືນຈຳນວນເຕັມ 64 ບິດທຳອິດໃນລຳດັບ little-endian

### ຕົ້ນໄມ້ຍ່ອຍແບບກ້ອນ ແລະ ການລວມແບບຂະໜານ

- `hash_with(data, on_block, block_size?)`: ທ່ອງຜ່ານຕາມຂະໜາດກ້ອນກຳລັງຂອງ 2 ສົ່ງອອກ `(offset, block_len, sub_hash)` ຂອງແຕ່ລະກ້ອນ ແລະ ສົ່ງຄືນຄ່າແຮຊຮາກ
- `hash_blocks(data, block_size?)`: ສົ່ງຄືນທູເປຼ `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: ຄຳນວນຄ່າແຮຊຍ່ອຍຂອງກ້ອນຂໍ້ມູນດຽວຢູ່ຕຳແໜ່ງທີ່ຈັດແຖວຕາມ `offset` ແບບເອກະລາດ (ຖ້າຄວາມຍາວທັງໝົດບໍ່ເກີນຂະໜາດກ້ອນດຽວ ໃຫ້ຕັ້ງ `is_only = true`)
- `merge_root(hashes)`: ລວມຄ່າແຮຊຍ່ອຍຂອງແຕ່ລະກ້ອນທີ່ຈັດຕາມລຳດັບເພື່ອສ້າງຄ່າສະຫຼຸບຮາກຄືນໃນເທື່ອດຽວ
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`, ລວມຄ່າແຮຊຍ່ອຍແບບເພີ່ມເຕີມດ້ວຍສະໄຕຣມ

### ການຄຳນວນແບບເພີ່ມເຕີມດ້ວຍສະໄຕຣມ ແລະ ຄ່າຄົງທີ່

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: ສ້າງຕົວຄຳນວນແຮຊແບບສະໄຕຣມປະເພດຕ່າງໆ
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: ເພີ່ມຂໍ້ມູນ `BytesView` ແບບຕໍ່ເນື່ອງ, ດຶງຄ່າສະຫຼຸບອອກ ຫຼື ລີ້ສະຖານະ
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: ຄ່າຄົງທີ່ຂອງຄວາມຍາວມາດຕະຖານ
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, ມີເມທັດ `message()`

## ການປະເມີນປະສິດທິພາບ

${ ./bench.md }

ຊຳໂຣຕົ້ນທຳການປະເມີນ ແລະ ສະກິປັດສ້າງແຜນພາບ ເຫັນທີ່ [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
