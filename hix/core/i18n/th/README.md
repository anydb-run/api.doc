# hix/core

`hix` เป็นรันไทม์หลักของ RPC ฝั่งเซิร์ฟเวอร์ ทำหน้าที่ถอดรหัสคำขอแบบกลุ่ม จัดตารางการเรียกใช้ย่อยแบบขนาน และส่งคืนเฟรมการตอบกลับแบบสตรีมตามลำดับที่เสร็จสิ้น

ประสานงานการเขียน `Set-Cookie` และส่วนหัวการตอบกลับผ่าน write barrier ของส่วนหัวการตอบกลับ ใช้แคชบริบทกลุ่มเพื่อนำผลลัพธ์การดึงข้อมูลแบบอะซิงโครนัส เช่น ข้อมูลประจำตัวและรหัสยืนยัน ที่อยู่ในกลุ่มเดียวกันกลับมาใช้ซ้ำ และยกเลิกงานที่ยังไม่เสร็จโดยอัตโนมัติเมื่อไคลเอนต์ตัดการเชื่อมต่อหรือหมดเวลา

ดูข้อกำหนดโปรโตคอลการสื่อสารออนไลน์ได้ที่ [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) และดูโครงสร้างพื้นฐานบริการ HTTP ได้ที่ [http/srv](https://github.com/anydb-run/api/tree/main/http/srv)

## ตัวอย่างการใช้งาน

นำเข้าใน `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

สร้างการใช้งาน `RpcHandler` และเชื่อมต่อเป็นบริการ HTTP:

```moonbit
priv struct MyApi {
  ext_user : @core.ExtKey[String]
}

impl @core.RpcHandler for MyApi with fn func_meta(_self, func_id) {
  match func_id {
    1U => { is_stream: false, writes_head: false, name: "echo", }
    2U => { is_stream: false, writes_head: true, name: "signin", }
    3U => { is_stream: true, writes_head: false, name: "ticks", }
    _ => @core.FuncMeta::default()
  }
}

impl @core.RpcHandler for MyApi with fn call(self, ctx, func_id, _call_id, arg, tx) {
  match func_id {
    1U => {
      // การเรียกใช้หลายครั้งในกลุ่มเดียวกันจะแชร์ผลลัพธ์จากตัวดึงข้อมูลชุดเดียว
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // หลังจากประกาศ writes_head แล้ว สามารถเขียนส่วนหัวการตอบกลับและ Cookie ได้อย่างปลอดภัย
      @core.SetCookie(ctx).set_max("sid", "tok")
      @core.SetHeader(ctx).set("X-Role", "member")
      tx.send_ok("ok")
    }
    3U => {
      let stx : @core.StreamTx[UInt32] = @core.StreamTx(tx)
      for i in 0U..<5U {
        if !stx.send(i) {
          break
        }
      }
      tx.send_status(StreamEnd)
    }
    _ => tx.send_status(MissFunc)
  }
}

// เชื่อมต่อกับเราเตอร์และกำหนดค่าพารามิเตอร์การประมวลผลแบบกลุ่ม
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## คำอธิบายอินเทอร์เฟซ

### การจัดตารางและค่ากำหนดของบริการ

- `RpcHandler`: ลักษณะเฉพาะการกระจายเอนด์พอยต์ฝั่งเซิร์ฟเวอร์ ประกอบด้วย `func_meta(func_id)` และ `call(ctx, func_id, call_id, arg, tx)` แบบอะซิงโครนัส
- `FuncMeta`: เมตาข้อมูลสำหรับการจัดตารางฟังก์ชันแบบสแตติก ประกอบด้วยฟิลด์ `is_stream`, `writes_head` และ `name` สร้างค่าเริ่มต้นได้ด้วย `FuncMeta::default()`
- `RpcConfig`: ค่ากำหนดขีดจำกัดการประมวลผลแบบกลุ่มและเวลาหมดเวลา ประกอบด้วย `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` และ `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: คำนวณขีดจำกัดจำนวนไบต์ของร่างคำขอรวมกับค่าใช้จ่ายส่วนเมตาข้อมูล
- `RpcService(handler, cfg?)`: ห่อหุ้ม `RpcHandler` ให้เป็น `@srv.Service` รับคำขอแบบกลุ่มผ่าน `PUT` และส่งคืนเฟรมแบบสตรีม
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: จำนวนมิลลิวินาทีของเวลาหมดเวลาในการรอค่าเริ่มต้นของ write barrier สำหรับส่วนหัวการตอบกลับ

### บริบทของกลุ่มและตัวดึงข้อมูล

- `Ctx(req, extra_li?, resp_headers?)`: บริบทการทำงานที่ใช้ร่วมกันสำหรับคำขอแบบกลุ่มผ่าน HTTP หนึ่งครั้ง
- `Ctx::extract(key, loader)`: ดึงข้อมูลตามคีย์ที่ระบุประเภท `ExtKey[T]` โดยเรียกใช้ `loader` เพียงครั้งเดียวในกลุ่มเดียวกัน และแคชผลลัพธ์หรือข้อผิดพลาด
- `ExtKey()`: จัดสรรคีย์ประเภทตัวดึงข้อมูลของกลุ่มที่ไม่ซ้ำกันในระดับระบบ
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: อ่านส่วนหัวของคำขอพื้นฐาน โดเมน IP ของไคลเอนต์ที่วิเคราะห์แล้ว คุณสมบัติของคำขอ และตัวแปรสภาพแวดล้อม
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: อ่านข้อมูลส่วนขยายของกลุ่มหรือคำตอบรหัสยืนยันตามประเภทไบต์
- `Ctx::resp_headers()`: รับชุดส่วนหัวการตอบกลับที่จะถูกส่งหลังจาก write barrier ถูกปล่อย
- `ClientIp` / `extract_client_ip(ctx)`: ดึง IP ของไคลเอนต์ที่ผ่านการวิเคราะห์โดย `@mw.RealIp` หรือที่อยู่ฝั่งตรงข้าม และแปลงเป็นสตริงด้วย `to_string()`
- `SetHeader(ctx)`: มีฟังก์ชัน `set(name, value)` และ `append(name, value)` สำหรับเขียนส่วนหัวการตอบกลับ
- `SetCookie(ctx)`: มีฟังก์ชัน `set(attr)`, `set_max(name, value, domain?)` และ `del(name, domain?)` สำหรับเขียน `Set-Cookie`

### เฟรมการตอบกลับและการส่งแบบสตรีม

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: ส่งเฟรมสถานะสำเร็จและค่าส่งคืนที่เข้ารหัสด้วย `icode`
- `FrameTx::send_err(err)`: ส่งเฟรมข้อผิดพลาดทางธุรกิจและค่าข้อผิดพลาดที่เข้ารหัสด้วย `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: ส่งเฟรมสถานะตามโปรโตคอลที่ระบุและปล่อย write barrier โดยอัตโนมัติ
- `FrameTx::release_head()` / `FrameTx::is_closed()`: ปล่อย write barrier ด้วยตนเองหรือตรวจสอบว่าไคลเอนต์ตัดการเชื่อมต่อแล้วหรือไม่
- `StreamTx(tx)`: ห่อหุ้ม `FrameTx` ให้เป็นตัวส่งแบบสตรีมฝั่งเซิร์ฟเวอร์ มีฟังก์ชัน `send(item)`, `send_raw(payload)` และ `is_closed()`
- `StatusError`: ข้อยกเว้นสถานะที่ถูกโยนโดยตัวดึงข้อมูลหรือตรรกะเสริม ประกอบด้วย `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` และ `message()`
