# demo/app

แพ็กเกจหลักสำหรับประกอบเส้นทางของแอปพลิเคชันตัวอย่างแบบ full-stack ที่รองรับหลายเป้าหมาย ใช้งานได้ทั้งบน Native และ Cloudflare Workers

รวมบริการ RPC `/todo` และ `/probe` ที่สร้างโดยตัวสร้างโค้ด, เอนด์พอยต์ตรวจสอบสถานะ `/health`, CAPTCHA แบบคลิก, Cookie ของอุปกรณ์, การจำกัดขนาด request body, CORS, การระบุ IP จริง และมิดเดิลแวร์บันทึกข้อมูลการเชื่อมต่อ

ดูคำจำกัดความอินเทอร์เฟซตัวอย่างได้ที่ [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) และ [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) ส่วนโค้ดที่สร้างขึ้นดูได้ที่ [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen)

## ตัวอย่างการใช้งาน

นำเข้าใน `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

สร้างบริการเส้นทางแล้วนำไปผูกกับเซิร์ฟเวอร์ HTTP โฮสต์:

```moonbit
// สร้างอินสแตนซ์ของบริการโดยใช้ที่เก็บ CAPTCHA ในหน่วยความจำแบบเริ่มต้น
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// หรือส่งที่เก็บ CAPTCHA ที่กำหนดเองเข้าไปอย่างชัดเจน (เช่น @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

รันการทดสอบแบบครบวงจรเพื่อตรวจสอบ health check, CAPTCHA, RPC แบบกลุ่ม, การส่งข้อมูลแบบสตรีม และอินเทอร์เฟซสำหรับตรวจสอบ:

```bash
moon test demo/app
```

## คำอธิบายอินเทอร์เฟซ

- `DEFAULT_BODY_LIMIT`: ขีดจำกัดสูงสุดของขนาด request body ในหน่วยไบต์ตามค่าเริ่มต้น กำหนดไว้คงที่ที่ 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: สร้าง `@srv.Service` แบบสมบูรณ์โดยใช้ที่เก็บ CAPTCHA ในหน่วยความจำ หากไม่ได้ให้ค่า salt ที่มีความยาวถูกต้อง จะสุ่มสร้างค่าขึ้นมาโดยอัตโนมัติ
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: สร้างบริการเส้นทางโดยใช้ที่เก็บที่รองรับอินเทอร์เฟซ `@captcha.Store` ใดๆ ก็ได้ จากนั้นผูก health check, เส้นทาง RPC ที่สร้างขึ้น รวมถึง `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp` และ `TraceLog` ตามลำดับ
- `reset_demo_state()`: รีเซ็ตสถานะของที่เก็บรายการสิ่งที่ต้องทำในหน่วยความจำของตัวอย่าง (ใช้สำหรับแยกส่วนการทดสอบ)
