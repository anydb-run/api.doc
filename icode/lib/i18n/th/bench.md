จากชุดข้อมูล 4 ชุดของ [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (ได้แก่ `log`, `mesh`, `minecraft_savedata` และ `mk48`) เมื่อเปรียบเทียบ `icode` กับ `moonbitlang/protobuf` อย่างเป็นทางการและไลบรารีมาตรฐาน `@json` บน Native (Apple M2 Max) และ Wasm-GC (moonrun release):

- เมื่อเทียบกับ `moonbitlang/protobuf`：การซีเรียลไลซ์แบบสองเป้าหมายมีปริมาณงานเฉลี่ยเรขาคณิตเพิ่มขึ้น 16.5 เท่า การดีซีเรียลไลซ์เพิ่มขึ้น 10.8 เท่า ขนาดดิบลดลง 57.5%
- เมื่อเทียบกับ `core/json`：การซีเรียลไลซ์แบบสองเป้าหมายมีปริมาณงานเฉลี่ยเรขาคณิตเพิ่มขึ้น 23.6 เท่า การดีซีเรียลไลซ์เพิ่มขึ้น 28.8 เท่า ขนาดดิบลดลง 87.6%

![การเปรียบเทียบปริมาณงานการซีเรียลไลซ์และดีซีเรียลไลซ์ของ MoonBit（Native และ Wasm-GC）](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![การเปรียบเทียบขนาดการเข้ารหัสของ MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- ปริมาณงานเฉลี่ยเรขาคณิตที่เพิ่มขึ้นเมื่อเทียบกับ `moonbitlang/protobuf`：การซีเรียลไลซ์ 31.0 เท่า การดีซีเรียลไลซ์ 8.9 เท่า
- ปริมาณงานเฉลี่ยเรขาคณิตที่เพิ่มขึ้นเมื่อเทียบกับ `core/json`：การซีเรียลไลซ์ 33.1 เท่า การดีซีเรียลไลซ์ 26.7 เท่า

- `log`（บันทึกโครงสร้าง 10,000 รายการ）：ปริมาณงานการซีเรียลไลซ์ `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s；ปริมาณงานการดีซีเรียลไลซ์ `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh`（สามเหลี่ยม 3D 25,000 รูป）：ปริมาณงานการซีเรียลไลซ์ `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s；ปริมาณงานการดีซีเรียลไลซ์ `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata`（ข้อมูลผู้เล่นแบบซ้อนกัน 500 รายการ）：ปริมาณงานการซีเรียลไลซ์ `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s；ปริมาณงานการดีซีเรียลไลซ์ `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48`（การอัปเดตเอนทิตี 1,000 รายการ）：ปริมาณงานการซีเรียลไลซ์ `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s；ปริมาณงานการดีซีเรียลไลซ์ `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- ปริมาณงานเฉลี่ยเรขาคณิตที่เพิ่มขึ้นเมื่อเทียบกับ `moonbitlang/protobuf`：การซีเรียลไลซ์ 8.8 เท่า การดีซีเรียลไลซ์ 13.0 เท่า
- ปริมาณงานเฉลี่ยเรขาคณิตที่เพิ่มขึ้นเมื่อเทียบกับ `core/json`：การซีเรียลไลซ์ 16.8 เท่า การดีซีเรียลไลซ์ 31.1 เท่า

- `log`（บันทึกโครงสร้าง 10,000 รายการ）：ปริมาณงานการซีเรียลไลซ์ `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s；ปริมาณงานการดีซีเรียลไลซ์ `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh`（สามเหลี่ยม 3D 25,000 รูป）：ปริมาณงานการซีเรียลไลซ์ `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s；ปริมาณงานการดีซีเรียลไลซ์ `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata`（ข้อมูลผู้เล่นแบบซ้อนกัน 500 รายการ）：ปริมาณงานการซีเรียลไลซ์ `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s；ปริมาณงานการดีซีเรียลไลซ์ `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48`（การอัปเดตเอนทิตี 1,000 รายการ）：ปริมาณงานการซีเรียลไลซ์ `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s；ปริมาณงานการดีซีเรียลไลซ์ `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### ขนาดการเข้ารหัสและค่า digest ที่แน่นอน

- `log` (บันทึกโครงสร้าง 10,000 รายการ): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (ประหยัด 59.4%), `json` 1.76 MiB (ประหยัด 80.5%)
- `mesh` (สามเหลี่ยม 3D 25,000 รูป): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (ประหยัด 40.0%), `json` 7.47 MiB (ประหยัด 86.6%)
- `minecraft_savedata` (โปรไฟล์ผู้เล่นซ้อนกัน 500 ไฟล์): `icode` 168.1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599.2 KiB (ประหยัด 72.0%), `json` 1.64 MiB (ประหยัด 90.0%)
- `mk48` (การอัปเดตเอนทิตี 1,000 รายการ): `icode` 856.1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1.75 MiB (ประหยัด 52.2%), `json` 9.21 MiB (ประหยัด 90.9%)
