# hix/wire

`hix` นิยามโพรโทคอลไบนารีสำหรับ RPC และไลบรารีเข้ารหัส/ถอดรหัสเฟรมแบบ zero-copy

นิยามรูปแบบข้อมูลสำหรับคำขอแบบกลุ่มของไคลเอนต์ `CallLi` (เข้ารหัสด้วย `icode`) และเฟรมการตอบสนองแบบสตรีมของเซิร์ฟเวอร์ `Frame` พร้อมฟังก์ชันเข้ารหัส/ถอดรหัสจำนวนเต็มไม่มีเครื่องหมายความยาวแปรผัน LEB128 ในตัว การจับคู่ enum สถานะ และการตรวจสอบขอบเขตการประมวลผลแบบกลุ่ม

ดูการนำไปใช้สำหรับการจัดตารางเวลาขณะรันไทม์ได้ที่ [hix/core](https://github.com/anydb-run/api/tree/main/hix/core)

## ตัวอย่างการใช้งาน

นำเข้าใน `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

สร้างการตรวจสอบคำขอแบบกลุ่มและเข้ารหัส/ถอดรหัสเฟรมการตอบสนอง:

```moonbit
// สร้างการเรียกแบบกลุ่มที่มีข้อมูลส่วนขยายและตรวจสอบขอบเขต
let batch = @wire.CallLi(
  [1U],
  [7U],
  [b"\xaa\xbb"],
  extra_li=[@wire.CallExtra(CaptchaAnswer, b"ans")],
)
if batch.check() is None {
  let req_bytes = batch.icode_encode()
  let decoded_req = @wire.CallLi::icode_decode(req_bytes)
  ignore(decoded_req)
}

// เข้ารหัสและวนซ้ำเฟรมการตอบสนองแบบสตรีม
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## คำอธิบายอินเทอร์เฟซ

### คำขอแบบกลุ่มและส่วนขยาย

- `CallLi(id_li, func_li, arg_li, extra_li?)`: คำอธิบายการเรียกแบบกลุ่มที่ส่งพร้อมกับคำขอ HTTP หนึ่งครั้ง รองรับการตรวจสอบความถูกต้องของพารามิเตอร์ด้วย `icode_encode()`, `icode_decode(bytes, limit?)` และ `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: ข้อมูลส่วนขยายที่แนบไปกับคำขอทั้งหมด ประกอบด้วยฟิลด์ `kind` และ `data`
- `ExtraKind`: enum สำหรับประเภทส่วนขยาย ปัจจุบันมี `CaptchaAnswer` และเมธอดแปลงค่า `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`: ค่าคงที่ไบต์สำหรับประเภทส่วนขยายคำตอบแคปช่า
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: ค่าเริ่มต้นสำหรับขีดจำกัดการเรียกต่อกลุ่ม ขีดจำกัดความยาวพารามิเตอร์ตัวเดียว และขีดจำกัดขนาดร่างคำขอทั้งหมด

### เฟรมการตอบสนองและสถานะแมชชีน

- `Frame(call_id, state, payload)`: โครงสร้างเฟรมการตอบสนอง RPC หนึ่งรายการ มีรูปแบบเป็น `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: เข้ารหัสเป็น `Bytes` หรือเพิ่มเข้าไปโดยตรงใน `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: ถอดรหัสเฟรมเดียวจากตำแหน่งออฟเซ็ตที่ระบุ หรือสไลซ์ข้อมูลแบบ zero-copy และคืนค่าออฟเซ็ตของเฟรมถัดไป
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: ถอดรหัสเฟรมการตอบสนองทั้งหมด หรือวนซ้ำโดยเรียกใช้ callback สำหรับแต่ละเฟรม (จะหยุดก่อนกำหนดหาก callback คืนค่า `false`)
- `State`: enum สถานะของเฟรม ประกอบด้วย `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr` พร้อมเมธอด `to_byte()`, `from_byte(b)` และ `is_terminal()`
- `FrameError`: ประเภทข้อผิดพลาดในการถอดรหัสเฟรม ประกอบด้วย `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` และ `message()`
