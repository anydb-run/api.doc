# ihash

ไลบรารีแฮชความเร็วสูง XOF และคีย์สตรีมแบบสุ่มตำแหน่ง (seekable) ที่ใช้ฟังก์ชันรอบ AES และการพับข้อมูลแบบต้นไม้หลายชั้นด้วย SIMD มีพฤติกรรมสอดคล้องกับโปรโตคอล Rust [ihash](https://github.com/u220/ihash) และให้ผลลัพธ์บิตที่สอดคล้องกันในทุกเป้าหมายของแบ็กเอนด์

เป้าหมาย Native ใช้ ARMv8 Crypto AES และ x86_64 AVX-512 VAES / AES-NI (กระจายโค้ดขณะรัน และกลับไปใช้สเกลาร์เพื่อความเข้ากันได้กับโปรเซสเซอร์ที่ไม่มีคำสั่งฮาร์ดแวร์) เป้าหมาย Wasm เปิดใช้งาน SIMD128 VPERM AES ส่วนเป้าหมาย Wasm-GC และ JS รัน T-Table AES แบบไม่จัดสรรฮีป (zero-heap allocation) ครอบคลุมการสรุปข้อมูลหลายความกว้าง `Hasher` แบบแฮชเพิ่มส่วน และตัวอ่านคีย์สตรีม `Stream` ที่รองรับ `seek` / `fork`

## ตัวอย่างการใช้งาน

นำเข้าใน `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

คำนวณการสรุปข้อมูลหลายความกว้างบิต เขียนแบบเพิ่มส่วน และสร้างคีย์สตรีมที่แน่นอน:

```moonbit
// คำนวณการสรุปข้อมูลขนาด 64 บิตและ 256 บิตในครั้งเดียว
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// เขียนแบบสตรีมเพิ่มส่วนสำหรับสเกลาร์และไบต์สไลซ์หลายประเภท
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// สร้างคีย์สตรีมที่สามารถสุ่มตำแหน่ง (seek) และแยกสาขา (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## คำอธิบายอินเทอร์เฟซ

### การคำนวณการสรุปข้อมูล

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: รับ `BytesView` แบบ zero-copy และระบุ `seed` ได้ตามต้องการ เพื่อคำนวณการสรุปข้อมูลแบบ little-endian ในความกว้างต่าง ๆ
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: อินเทอร์เฟซการสรุปข้อมูลแบบ zero-copy สำหรับ `FixedArray[Byte]`

### การเขียนแบบเพิ่มส่วนและคีย์สตรีม

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## การประเมินประสิทธิภาพ

${ ./bench.md }

ดูซอร์สโค้ดสำหรับการประเมินและสคริปต์สร้างกราฟได้ที่ [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench)
