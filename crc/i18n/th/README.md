# crc

ไลบรารีการตรวจสอบความซ้ำซ้อนแบบวนซ้ำ (CRC) ที่พัฒนาด้วย MoonBit ล้วน รองรับเป้าหมาย Native, Wasm-GC, Wasm และ JS。

มี CRC16-XMODEM, CRC16-CCITT-FALSE รวมถึง CRC32 และ CRC32C ที่เพิ่มประสิทธิภาพด้วยการค้นหาตารางแบบขนานในตัว พร้อมเครื่องคำนวณสตรีมแบบเพิ่มส่วนและอินเทอร์เฟซสำหรับรวมค่าด้วยเมทริกซ์ GF(2)。

## ตัวอย่างการใช้งาน

นำเข้าใน `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

คำนวณในครั้งเดียว หรือคำนวณแบบเพิ่มส่วนเป็นชุดแล้วรวมค่าเช็กซัม:

```moonbit
// คำนวณ CRC16-XMODEM, CRC32 และ CRC32C ในครั้งเดียว
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// รีเซ็ตและนำกลับมาใช้ใหม่หลังคำนวณแบบเพิ่มส่วนเป็นชุด
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// รวมค่าเช็กซัมของข้อมูลสองส่วนได้โดยไม่ต้องใช้ข้อมูลต้นฉบับ
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## อัลกอริทึมและคุณสมบัติ

- ทุกอินเทอร์เฟซรับ `BytesView` ทำให้อ่านข้อมูลเป็นส่วนย่อยได้โดยไม่ต้องคัดลอก
- CRC32 และ CRC32C ใช้ลูปหลักแบบค้นหาตารางด้วยการแบ่งส่วน โดยประมวลผลหลายไบต์พร้อมกันในแต่ละรอบเพื่อเพิ่มอัตราการประมวลผลข้อมูลบล็อกขนาดใหญ่
- `crc32_combine` และ `crc32c_combine` ใช้การยกกำลังเร็วของเมทริกซ์ GF(2) เพื่อรวมค่าเช็กซัมของแต่ละส่วนในเวลาแบบลอการิทึม

## คำอธิบายอินเทอร์เฟซ

### การตรวจสอบ 16 บิต

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: คำนวณ CRC16-XMODEM ของไบต์สไลซ์หรือสตริง ASCII ล้วนในครั้งเดียว (ค่าเริ่มต้นเป็นศูนย์ทั้งหมด เหมาะสำหรับการแฮชสล็อตของคลัสเตอร์)
- `crc16_ccitt(data)`: คำนวณ CRC16-CCITT-FALSE ในครั้งเดียว
- `Crc16::xmodem()` / `Crc16::ccitt()`: สร้างเครื่องคำนวณแบบเพิ่มส่วน ใช้ร่วมกับ `update(chunk)`, `finalize()` และ `reset()`

### การตรวจสอบ 32 บิต

- `crc32(data)` / `crc32c(data)`: คำนวณค่าเช็กซัม IEEE 802.3 และ Castagnoli ในครั้งเดียว
- `Crc32::ieee()` / `Crc32::castagnoli()`: สร้างเครื่องคำนวณแบบเพิ่มส่วน ใช้ร่วมกับ `update(chunk)`, `finalize()` และ `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: รวมค่าเช็กซัมของข้อมูลสองส่วนที่อยู่ติดกันให้เป็นค่าเช็กซัมของข้อมูลที่ต่อกัน

ดูซอร์สโค้ดและชุดทดสอบได้ที่ [crc](https://github.com/anydb-run/api/tree/main/crc)。
