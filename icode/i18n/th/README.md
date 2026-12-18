# anydb/icode

ไลบรารี MoonBit สำหรับการ serialize และ deserialize ไบนารีแบบคอลัมน์ที่รองรับทั้ง Native (LLVM) และ Wasm-GC พร้อมความเข้ากันได้ระดับไบต์กับ little-endian wire protocol ของ `icode` เวอร์ชัน Rust และ `@i18n.site/icode` เวอร์ชัน JS

จัดกลุ่มฟิลด์ประเภทเดียวกันใหม่ตามคอลัมน์ ผสานการบีบอัดระดับบิต การแก้ไขค่าผิดปกติแบบ PFOR พจนานุกรมแบ่งส่วนสตริง และช่องทาง v128 SIMD / สเกลาร์ เพื่อให้ได้ทั้ง throughput สูงและขนาดข้อมูลหลังเข้ารหัสที่เล็ก

## การติดตั้งและการกำหนดค่า

เพิ่ม dependency ด้านรันไทม์ในโปรเจกต์และติดตั้งเครื่องมือบรรทัดคำสั่งสำหรับสร้างโค้ด:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

ในไดเรกทอรีแพ็กเกจที่ต้องการซีเรียลไลซ์/ดีซีเรียลไลซ์ ให้กำหนดค่า `moon.pkg` (โดยใช้เนมสเปซคุณสมบัติเครื่องมือภายนอกของ MoonBit `#icode.*` คอมไพเลอร์จะไม่มีคำเตือนและไม่จำเป็นต้องปิดการแจ้งเตือนใด ๆ):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## เริ่มต้นใช้งานอย่างรวดเร็ว

ระบุ `#icode._` บนโครงสร้างหรือ enum (หรือระบุ `#icode.encode` / `#icode.decode` แยกต่างหาก):

```moonbit
#icode._
pub enum Kind {
  Sensor
  Gateway
}

#icode._
pub struct Metric {
  id : UInt
  kind : Kind
  label : String
  value : Float
}
```

รัน `icode-gen` เพื่อสร้างโค้ด encode/decode เป็นไฟล์ `*.icode.mbt` ในไดเรกทอรีเดียวกัน (ใช้ `icode-gen --check` ในโหมดตรวจสอบ CI):

```bash
icode-gen
icode-gen --check
```

serialize หรือ deserialize โดยตรงในโค้ดธุรกิจ:

```moonbit
// encode และ decode โดยตรง
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// ใช้ output buffer ซ้ำเพื่อลดการ allocate หน่วยความจำ
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// กำหนดขีดจำกัดความยาว decode แบบกำหนดเอง (ป้องกัน input ผิดรูปแบบที่มุ่งร้าย)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## องค์ประกอบของโมดูล

- `anydb/icode/lib`: รันไทม์หลักสำหรับไบนารีแบบคอลัมน์ (`Encode`, `Decode`, `Out`, `IcodeError`, ตัวถอดรหัสการบีบอัดแบบ SIMD และสเกลาร์)
- `anydb/icode/ast`: ไลบรารีวิเคราะห์ไวยากรณ์และสร้างโค้ด `#icode.*` ที่พัฒนาต่อยอดจาก `moonbitlang/parser`
- `anydb/icode/icode-gen`: เครื่องมือสร้างโค้ดแบบสแตนด์อโลน `icode-gen` สแกนซอร์สโค้ดและสร้างไฟล์ `*.icode.mbt`

## การประเมินประสิทธิภาพ

ใช้ชุดข้อมูล benchmark 4 ชุด ได้แก่ `log`, `mesh`, `minecraft_savedata`, `mk48` เทียบกับ `moonbitlang/protobuf` และ `@json` อย่างเป็นทางการ ในสภาพแวดล้อม Native (Apple M2 Max) และ Wasm-GC (moonrun release):

- เมื่อเทียบกับ `moonbitlang/protobuf`: ปริมาณงานเฉลี่ยเรขาคณิตของการซีเรียลไลซ์บนสองเป้าหมายเพิ่มขึ้น 16.5 เท่า (Native 31.0 เท่า, Wasm-GC 8.8 เท่า) ดีซีเรียลไลซ์เพิ่มขึ้น 10.8 เท่า (Native 8.9 เท่า, Wasm-GC 13.0 เท่า) ขนาดไฟล์ดิบลดลง 57.5%
- เมื่อเทียบกับ `core/json`: ปริมาณงานเฉลี่ยเรขาคณิตของการซีเรียลไลซ์บนสองเป้าหมายเพิ่มขึ้น 23.6 เท่า (Native 33.1 เท่า, Wasm-GC 16.8 เท่า) ดีซีเรียลไลซ์เพิ่มขึ้น 28.8 เท่า (Native 26.7 เท่า, Wasm-GC 31.1 เท่า) ขนาดไฟล์ดิบลดลง 87.6%

![เปรียบเทียบปริมาณงานการซีเรียลไลซ์และดีซีเรียลไลซ์ของ MoonBit (Native และ Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![เปรียบเทียบขนาดข้อมูลหลังเข้ารหัสของ MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
