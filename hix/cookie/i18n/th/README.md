# hix/cookie

Middleware สำหรับออก Device Cookie แบบ stateless (ชื่อ default `i`) พร้อม update อัตโนมัติและดึง user identity แบบ asynchroneous

Device identifier แต่ละตัวถูก encode จาก cryptographic random 16 byte และ issuance days 3 byte เป็น base64url string ยาว 26 ตัวอักษร โดยครั้งแรกที่เข้าถึงจะออก `HttpOnly` long-lived Cookie ให้โดยอัตโนมัติ เมื่อถึงช่วงเวลา update จะเลื่อน update ให้อัตโนมัติ และรองรับการ lazy-load user session ID ตามต้องการ

หากต้องการดึง registrable domain eTLD+1 โดยอัตโนมัติจาก Public Suffix List เพื่อ share Cookie ข้าม subdomain ให้ใช้งานร่วมกับ [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl)

## ตัวอย่างการใช้งาน

นำเข้าใน `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

กำหนดค่า middleware และดึง device กับ user identity ใน RPC handler:

```moonbit
// สร้าง middleware พร้อม callback สำหรับ query user identity
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // คืนค่า 0UL หมายความว่ายังไม่ login (guest) ค่าที่ไม่ใช่ศูนย์คือ user ID ของผู้ใช้ที่ login แล้ว
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// ดึงตามต้องการใน RPC handler (ผลลัพธ์ถูก cache อัตโนมัติใน batch เดียวกัน)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## คำอธิบาย API

### Middleware และนโยบาย Domain

- `CookieI()`: สร้าง default device Cookie middleware (ชื่อ `"i"`, เฉพาะโดเมนปัจจุบัน, update ใหม่ default 12 วัน)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: สร้างและติดตั้ง async callback สำหรับ resolve user identity ตัวหลังรับ `@srv.Request` เพิ่มเติม
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: กำหนดชื่อ Cookie, นโยบายโดเมน, attribute `Secure` และว่า trust `X-Forwarded-Host` หรือไม่
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: กำหนดช่วงเวลา update ใหม่และแหล่งข้อมูลเวลา
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: กำหนดหรือแทนที่ async user identity resolver บน instance ที่มีอยู่แล้ว
- `CookieI::wrap(next)`: implement `@srv.Layer` โดย inject device identifier และ query callback เข้า request attribute และเขียน `Set-Cookie` เมื่อจำเป็น
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: กำหนด policy `Domain` แบบ Host-Only, โดเมนตายตัว หรือ custom parse

### การดึง Identity และ Data Type

- `extract_device(ctx)`: ดึง `DeviceId` ของ batch ปัจจุบัน หากยังไม่มี middleware ติดตั้งจะสร้าง identifier ใหม่ชั่วคราว
- `extract_guest_uid(ctx)`: เรียก callback query ที่กำหนดไว้เพื่อยก `GuestUid` (ยังไม่ login เป็น `0`) และใช้ cache ร่วมกับ `extract_uid` ใน batch เดียวกัน
- `extract_uid(ctx)`: ดึง `Uid` ของ user ที่ login แล้ว หาก query คืนค่า `0` จะ throw `NeedSignin` status error
- `DeviceId`: ให้ `to_bytes()`, `to_base64()` (routing key 22 ตัวอักษร), `is_new()` และ `is_renewed()`
- `Uid` / `GuestUid`: wrapper type ของ user identity ใช้ `val()` เพื่อดึง `UInt64` identifier
- `CookieError`: error จาก validation ของ config มี `BadDomain`, `BadName` และ `message()`

### Encoding และค่าคงที่ช่วย

- `b64url_encode(data)` / `b64url_decode(str)`: encode/decode base64url แบบไม่มี padding
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: ฟังก์ชันช่วย normalize โดเมนและตรวจสอบ syntax
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: ค่าคงที่ของชื่อ Cookie default, จำนวนวินาที update ใหม่ default, จำนวน byte ของ device identifier และขีดจำกัดอายุการใช้งาน
