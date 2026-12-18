# hix/cookie/psl

การแยกวิเคราะห์โดเมนที่จดทะเบียนได้และการขยายนโยบายโดเมน Cookie บนพื้นฐานรายการ public suffix.

ใช้คลังกฎในตัวเพื่อกำจัด multi-level public suffix และตรวจสอบ port กับอักขระที่ผิดกฎ ให้ [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) มีนโยบาย `CookieDomain` สำหรับแชร์ Cookie ข้าม subdomain อัตโนมัติ.

## ตัวอย่างการใช้งาน

นำเข้ามาใน `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

แยกโดเมนที่จดทะเบียนได้ของ request ออกมาและแชร์ Cookie ของอุปกรณ์อัตโนมัติ:

```moonbit
// ตั้งค่า Cookie Domain ของ api.example.com.cn เป็น example.com.cn โดยอัตโนมัติ
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// แยกและตรวจสอบโดเมนที่จดทะเบียนได้โดยเฉพาะ
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## คำอธิบายอินเทอร์เฟซ

- `auto_tld()`: คืนกลับนโยบาย `@cookie.CookieDomain` ที่คำนวณ eTLD+1 ของโดเมนที่จดทะเบียนได้แบบ dynamic ตามโดเมนของ request หากพบโดเมนแบบ single-label, IP หรือเป็น public suffix ล้วน ให้ fallback เป็น Host-Only
- `fixed(domain)`: ตรวจสอบว่า input เป็นโดเมนที่จดทะเบียนได้ถูกต้องและไม่ใช่ public suffix หากผ่านให้สร้าง `@cookie.CookieDomain` แบบ fixed หากไม่ผ่านให้ throw `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: แยก eTLD+1 ของ hostname ที่ถูก normalize (ตัด port จุดท้าย และแปลงเป็น lowercase) หาก input เป็น IP, localhost, public suffix ล้วน หรือ syntax ผิด ให้คืนกลับ `None`
