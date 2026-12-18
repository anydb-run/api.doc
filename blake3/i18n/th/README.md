# blake3

ไลบรารีแฮชเชิงวิทยาการเข้ารหัส BLAKE3 และการตรวจสอบ Merkle subtree แบบแบ่งบล็อก ซึ่งมีอินเทอร์เฟซและพฤติกรรมที่เข้ากันได้กับข้อกำหนด [b3_tree](https://github.com/u220/b3_tree) ของ Rust

รองรับการแฮชแบบครั้งเดียว, การสร้างดิจิทัลซิกเนเจอร์แบบเพิ่มขึ้นตามสตรีม, XOF ที่ขยายผลลัพธ์ได้ตามความยาวที่ต้องการ, การรับรองข้อความด้วยคีย์, การสร้างคีย์จากบริบท, การเรียกกลับค่าแฮชย่อยของแต่ละบล็อก และการรวมบล็อกแบบสตรีม (`Merger`) โดยจะแจกแจงส่วนขยายภาษา C ในขณะรันไทม์สำหรับเป้าหมาย Native ที่เปิดใช้งาน ARMv8 NEON และ x86_64 AVX-512F+BW / AVX2, เปิดใช้งานการบีบอัดแบบขนาน SIMD128 สำหรับเป้าหมาย Wasm และทำงานบนเป้าหมาย Wasm-GC กับ JS ด้วยการใช้รีจิสเตอร์แบบสเกลาร์ที่ไม่มีการจัดสรรหน่วยความจำ

## ตัวอย่างการใช้งาน

นำเข้าใน `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

คำนวณดิจิทัลซิกเนเจอร์มาตรฐาน, แฮชที่ใช้คีย์ และการรวมแบบเพิ่มขึ้นตามบล็อก:

```moonbit
// การแฮชแบบครั้งเดียวมาตรฐานและแฮชสไลซ์
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// การรับรองด้วยคีย์และการสร้างคีย์จากบริบท
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// ส่งออกแฮชย่อยของแต่ละบล็อกแบบครั้งเดียว เพื่อใช้ในการส่งต่อจากจุดที่หยุดและตรวจสอบบล็อก
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// คำนวณแฮชย่อยของบล็อกข้อมูลเดี่ยว ณ ตำแหน่งออฟเซ็ตโดยอิสระ จากนั้นนำมารวมกันตามลำดับเพื่อกู้คืนแฮชรูท
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

การแฮชแบบเพิ่มขึ้นตามสตรีม, การเรียกกลับค่าแฮชย่อยของแต่ละบล็อก และการรวมรูทแบบสตรีม:

```moonbit
// การเขียนแบบสตรีมมาตรฐานและการขยายเอาต์พุต (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// เขียนข้อมูลแบบสตรีมและกระตุ้นการเรียกกลับค่าแฮชย่อยเมื่อถึงขอบเขตของบล็อก
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// ใช้ตัวรวมแบบสตรีมเพื่อป้อนแฮชย่อยตามลำดับและกู้คืนแฮชรูท
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## คำอธิบายอินเทอร์เฟซ

### โหมดดิจิทัลซิกเนเจอร์พื้นฐานและคีย์

- `empty_hash()`: คืนค่าดิจิทัลซิกเนเจอร์ BLAKE3 มาตรฐานสำหรับอินพุตว่าง
- `hash(data)`: คำนวณดิจิทัลซิกเนเจอร์มาตรฐานของ `BytesView`
- `hash_xof(data, out_len)`: สร้างดิจิทัลซิกเนเจอร์แบบขยายได้ตามความยาวไบต์ที่ระบุ
- `keyed_hash(key, data)`: คำนวณ BLAKE3-MAC โดยใช้คีย์
- `derive_key(context, key_material)`: สร้างคีย์จากสตริงบริบทที่แยกโดเมน
- `hash_uint64_block(m0, ..., m15, block_len)`: บีบอัดบล็อกเดี่ยวที่บรรจุในรีจิสเตอร์ข้อความโดยไม่มีการจัดสรรหน่วยความจำ และคืนค่าจำนวนเต็ม 64 บิตแรกในรูปแบบ little-endian

### Merkle subtree และการรวมแบบขนาน

- `hash_with(data, on_block, block_size?)`: วนซ้ำตามขนาดบล็อกที่เป็นกำลังของ 2 เพื่อส่งออก `(offset, block_len, sub_hash)` ของแต่ละบล็อก และคืนค่าแฮชรูท
- `hash_blocks(data, block_size?)`: คืนค่าทูเพิล `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: คำนวณแฮชย่อยของข้อมูลบล็อกเดี่ยว ณ ตำแหน่งที่จัดเรียงตาม `offset` โดยอิสระ (เมื่อความยาวทั้งหมดไม่เกินขนาดบล็อก ให้ตั้งค่า `is_only = true`)
- `merge_root(hashes)`: รวมแฮชย่อยของแต่ละบล็อกที่เรียงลำดับแล้วในครั้งเดียวเพื่อกู้คืนดิจิทัลซิกเนเจอร์รูท
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`, สำหรับการรวมแฮชย่อยแบบเพิ่มขึ้นตามสตรีม

### การคำนวณแบบเพิ่มขึ้นผ่านสตรีมและค่าคงที่

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: สร้างตัวแฮชแบบสตรีมประเภทต่างๆ
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: เพิ่มข้อมูล `BytesView` แบบเพิ่มขึ้น, ดึงดิจิทัลซิกเนเจอร์ หรือรีเซ็ตสถานะ
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: ค่าคงที่ความยาวมาตรฐาน
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength` พร้อมเมธอด `message()`

## การประเมินประสิทธิภาพ

${ ./bench.md }

ดูซอร์สโค้ดสำหรับการประเมินผลและสคริปต์สร้างแผนภูมิได้ที่ [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench)
