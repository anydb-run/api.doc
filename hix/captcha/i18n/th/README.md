# hix/captcha

มิดเดิลแวร์ CAPTCHA แบบจุดคลิกและแพ็กเกจโพรโทคอลสายสำหรับเซิร์ฟเวอร์ RPC `hix`。

หลังจากติดตั้งมิดเดิลแวร์ HTTP routing แล้ว จะจัดการส่งโจทย์ไปที่ `POST /captcha` โดยอัตโนมัติ และเมื่อฟังก์ชันประมวลผล RPC เรียกใช้ `extract_captcha` จะถอดรหัสพิกัดการคลิกของผู้ใช้จากโหลดส่วนขยายของคำขอแบบกลุ่ม เรียกใช้การตรวจสอบระดับล่าง และเมื่อล้มเหลวหรือไม่มีข้อมูล จะส่งโจทย์ใหม่พร้อมเฟรมสถานะ `Captcha` โดยอัตโนมัติ。

เอนจิน CAPTCHA แบบอนุภาคระดับล่างดูที่ [captcha](https://github.com/anydb-run/api/tree/main/captcha) การจัดเก็บซีดแบบไร้สถานะโดยใช้ Valkey/Redis ดูที่ [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk)۔

## ตัวอย่างการใช้งาน

นำเข้าใน `moon.pkg`：

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

ติดตั้งมิดเดิลแวร์ CAPTCHA และดึงข้อมูลเพื่อตรวจสอบที่เอนด์พอยต์ RPC ที่ได้รับการป้องกัน：

```moonbit
// เริ่มต้นอินสแตนซ์ CAPTCHA ระดับล่างและติดตั้งมิดเดิลแวร์ (โดยค่าเริ่มต้นจะรับฟัง POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// เรียกใช้ตัวสกัดภายในอินเทอร์เฟซ RPC ที่ต้องการตรวจสอบว่าเป็นมนุษย์
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## คำอธิบายอินเทอร์เฟซ

### มิดเดิลแวร์และตัวสกัด

- `DEFAULT_CAPTCHA_PATH`: เส้นทางสำหรับสร้างความท้าทายโดยค่าเริ่มต้น `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: ขนาดไบต์สูงสุดที่อนุญาตสำหรับโหลดส่วนขยายของคำตอบจากการคลิก
- `CaptchaLayer(cap, path?)`: ดำเนินการตาม `@srv.Layer` ดักจับ `POST <path>` คืนค่าความท้าทายที่เข้ารหัสด้วย `icode` และตั้งค่า `Cache-Control: no-store` พร้อมฉีดเบื้องหลังการตรวจสอบเข้าไปใน RPC ฝั่งล่าง
- `Captcha()`: ประเภทเครื่องหมายแสดงว่า CAPTCHA ผ่านการตรวจสอบ
- `extract_captcha(ctx)`: ถอดรหัสคำตอบจากการคลิกจาก `ctx.captcha_answer()` และตรวจสอบ (ตรวจสอบเพียงครั้งเดียวต่อกลุ่ม); หากไม่มีข้อมูลหรือตรวจสอบล้มเหลว จะสร้างความท้าทายใหม่และโยน `Status(Captcha, ...)` ออกมาพร้อมโหลดส่วนขยายที่เข้ารหัส

### โพรโทคอลสายและเครื่องมือช่วยการเข้ารหัส

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: ประเภทห่อหุ้มสำหรับซีด CAPTCHA ขนาดคงที่ 16 ไบต์
- `WireKind` / `WireRound` / `WireChallenge`: โครงสร้างโพรโทคอลสายสำหรับความท้าทายที่สอดคล้องกับ `Captcha.hix` ฝั่งไคลเอนต์ รองรับ `icode_encode()` และ `icode_decode(bytes, limit?)`
- `ClickAnswer`: โครงสร้างคำตอบที่ไคลเอนต์ส่งมา ประกอบด้วย `seed` และอาร์เรย์พิกัด `clicks`
- `encode_challenge(ch)`: แปลง `@captcha.Challenge` เป็น `WireChallenge` และเข้ารหัสเป็นไบต์
- `decode_click_answer(bytes)`: ถอดรหัสคำตอบจากไคลเอนต์และคืนค่า `(seed, Array[@captcha.Click])`
