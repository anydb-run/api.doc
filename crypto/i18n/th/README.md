# crypto

ไลบรารีปริมานวิทยาการเข้ารหัสและขยายไบต์สุ่มที่พัฒนาด้วย MoonBit ล้วน รองรับทั้งเป้าหมาย Native และ Wasm-GC โดยไม่ต้องพึ่งพาการเชื่อมต่อวิทยาการเข้ารหัสที่ฝังอยู่ในรันไทม์

ครอบคลุม SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 และการเปรียบเทียบแบบเวลาคงที่ ตอบโจทย์การยืนยันตัวตน PostgreSQL SCRAM-SHA-256 / MD5 และการเข้ารหัสแฮช; ไบต์สุ่มบนฝั่ง Native จะอ่านแหล่งเอนโทรปีของระบบผ่านอินเทอร์เฟซวิทยาการเข้ารหัสของแพลตฟอร์ม ส่วนในสภาพแวดล้อมโฮสต์ Wasm-GC เช่น Cloudflare Workers สามารถฉีดแหล่งข้อมูลสุ่มจากโฮสต์ผ่านฮุคได้

## ตัวอย่างการใช้งาน

นำเข้าใน `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

คำนวณแฮชของข้อความ สร้างคีย์ และตรวจสอบด้วยการเปรียบเทียบแบบเวลาคงที่:

```moonbit
// คำนวณแฮช SHA-256 และ HMAC-SHA256
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// สร้างคีย์ด้วย PBKDF2 ตามกฎของ SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// ใช้การเปรียบเทียบแบบเวลาคงที่เพื่อหลีกเลี่ยงช่องโหว่ด้านเวลา (timing side-channel)
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

ในสภาพแวดล้อมที่ไม่มีอุปกรณ์สุ่มของระบบปฏิบัติการ (เช่น Cloudflare Workers) ให้ลงทะเบียนแหล่งข้อมูลสุ่มจากโฮสต์เมื่อเริ่มต้น:

```moonbit
// ฉีดตัวสร้างไบต์สุ่มระดับการเข้ารหัสที่โฮสต์จัดหาให้
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## คำอธิบายอินเทอร์เฟซ

### อัลกอริทึมแฮชและการยืนยันตัวตน

- `sha256(data)` / `sha256_hex(data)`: คำนวณ SHA-256 แบบไบต์ดิบหรือสตริงฐานสิบหก
- `sha1(data)` / `sha1_hex(data)`: คำนวณ SHA-1 แบบไบต์ดิบหรือสตริงฐานสิบหก (เช่น การตรวจสอบแฮชสคริปต์และการคำนวณแฮนด์เชค)
- `hmac_sha256(key, msg)`: คำนวณรหัสยืนยันข้อความ HMAC-SHA256
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: คำนวณคีย์ที่สร้างขึ้นด้วย PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`: คำนวณแฮช MD5 สำหรับการยืนยันตัวตนแบบ MD5 ดั้งเดิมของ PostgreSQL
- `constant_time_eq(a, b)`: เปรียบเทียบสไลซ์ไบต์ความยาวคงที่แบบเวลาคงที่

### การเข้ารหัสและข้อมูลสุ่มที่ปลอดภัย

- `hex_encode(data)` / `hex_decode(str)`: เข้ารหัสเป็นฐานสิบหกตัวพิมพ์เล็กและถอดรหัสสตริงฐานสิบหก ASCII ความยาวเลขคู่เท่านั้น หากฟอร์แมตไม่ถูกต้องจะโยน `CryptoError`
- `base64_encode(data)` / `base64_decode(str)`: เข้ารหัสและถอดรหัส Base64 มาตรฐาน หากฟอร์แมตผิดพลาดจะโยน `CryptoError`
- `base64url_encode(data)` / `base64url_decode(str)`: เข้ารหัสและถอดรหัส Base64 ปลอดภัยสำหรับ URL แบบไม่เติม (RFC 4648) ตรวจสอบบิตส่วนท้ายและโยน `CryptoError` หากข้อมูลนำเข้าไม่ถูกต้อง
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: รับไบต์สุ่มที่ปลอดภัย ลงทะเบียนฮุคแหล่งข้อมูลสุ่มกำหนดเอง และตรวจสอบว่าสภาพแวดล้อมปัจจุบันมี CSPRNG ใช้งานได้หรือไม่

ดูซอร์สโค้ดและชุดทดสอบได้ที่ [crypto](https://github.com/anydb-run/api/tree/main/crypto)
