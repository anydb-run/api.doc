# icode/lib

MoonBit ไลบรารีหลักสำหรับซีเรียไลเซชันและดีซีเรียไลเซชันไบนารีแบบคอลัมน์ รองรับเป้าหมายทั้ง Native (LLVM) และ Wasm-GC

ฟิลด์ประเภทเดียวกันจะถูกจัดเรียงใหม่และบีบอัดตามคอลัมน์ โดยเน้นทั้งขนาดที่เล็กและ throughput สูง พร้อมคงความสอดคล้องกับโปรโตคอล little-endian wire protocol ของ `icode` เวอร์ชัน Rust

## การประเมินประสิทธิภาพ

${ ./bench.md }

## ตัวอย่างการติดตั้งและการใช้งาน

ติดตั้ง dependencies และเครื่องมือสร้างโค้ด:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

นำเข้า runtime ใน `moon.pkg` (`#icode.*` อยู่ใน namespace คุณสมบัติเครื่องมือภายนอกของ MoonBit ไม่มีคำเตือนจากคอมไพเลอร์):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

เพิ่มแท็ก `#icode._` บน struct หรือ enum แล้วรัน `icode-gen` เพื่อสร้างโค้ด encode/decode ใน `*.icode.mbt` จากนั้นเรียกใช้ได้เลย:

```moonbit
// encode และ decode โดยตรง
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// วนใช้บัฟเฟอร์เอาต์พุตเพื่อลดการจัดสรรหน่วยความจำ
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// กำหนดขีดจำกัดความยาวการถอดรหัสเอง (เพื่อป้องกันอินพุตผิดรูปแบบจากเจตนาไม่ดี)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## อินเทอร์เฟซหลัก

- `encode`: แปลงค่าที่ implement `Encode` ให้เป็นสตรีมไบต์ little-endian ที่ deterministic
- `encode_with_out`: วนใช้บัฟเฟอร์ `Out` ในการซีเรียไลเซชัน
- `decode`: ถอดรหัสค่าที่ implement `Decode` โดยใช้ขีดจำกัดค่าเริ่มต้น หากล้มเหลวจะ throw `IcodeError`
- `decode_with_limit`: ถอดรหัสโดยใช้ขีดจำกัดความยาวคอลัมน์ที่กำหนดเอง
- `Out::new` / `Out::clear`: สร้างและรีเซ็ตบัฟเฟอร์ encode ที่วนใช้ใหม่ได้
- `IcodeError`: enum ของข้อผิดพลาดในการถอดรหัส (เช่น ออกนอกขอบเขต, encode ผิดรูปแบบ, UTF-8 validation ล้มเหลว, คีย์ซ้ำ ฯลฯ)
