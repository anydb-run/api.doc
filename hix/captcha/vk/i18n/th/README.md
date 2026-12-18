# hix/captcha/vk

เบื้องหลังการจัดเก็บเมล็ดพันธุ์ CAPTCHA แบบคลิก ไร้สถานะ โดยอิงจาก Redis / Valkey

รองรับ trait `Store` ของ [captcha](https://github.com/anydb-run/api/tree/main/captcha) โดยเขียนเมล็ดพันธุ์แบบ hex ของ challenge ที่ออกแล้วลง Valkey หรือ Redis ในรูปแบบคีย์พร้อม TTL และดำเนินการลบทันที (atomic delete) เพื่อป้องกัน replay ระหว่างการตรวจสอบ เหมาะสำหรับบริการแบบหลายอินสแตนซ์และการปรับใช้แบบไร้สถานะบน Cloudflare Workers

ดูมิดเดิลแวร์ CAPTCHA และการห่อหุ้มโปรโตคอลแบบสาย (wire protocol) ที่ [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) และไคลเอนต์ Valkey ที่ [vk](https://github.com/anydb-run/api/tree/main/vk)

## ตัวอย่างการใช้งาน

นำเข้าใน `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

ส่งอินสแตนซ์ไคลเอนต์ใดๆ ที่ implement `@vk_client.Executor` เพื่อสร้างตัวจัดเก็บและเชื่อมต่อกับบริการ CAPTCHA:

```moonbit
// สร้างตัวจัดเก็บโดยใช้ไคลเอนต์ Valkey หรือไคลเอนต์ Peer (คีย์พรีฟิกซ์เริ่มต้นคือ "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## คำอธิบายอินเทอร์เฟซ

- `VkCaptchaStore(exec, prefix?)`: สร้างตัวจัดเก็บ CAPTCHA ที่อิงจาก `@vk_client.Executor` โดยคีย์พรีฟิกซ์เริ่มต้นคือ `"cap:"`
- `Store::put(seed, ttl_s~)`: ดำเนินการ `SET <prefix><hex_seed> 1 EX <ttl_s>` เพื่อเขียนเมล็ดพันธุ์ที่รอการตรวจสอบ
- `Store::del(seed)`: ดำเนินการ `DEL <prefix><hex_seed>` เพื่อใช้เมล็ดพันธุ์และคืนค่าว่ามีอยู่หรือไม่ ข้อผิดพลาดจากการส่งข้อมูลหรือโปรโตคอลที่ระดับล่างจะถูกแปลงเป็น `StoreError` อย่างรวม
