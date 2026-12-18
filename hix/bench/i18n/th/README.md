# hix/bench

ชุดทดสอบประสิทธิภาพไมโครเบนช์มาร์กและการจัดตาราง end-to-end ของเฟรมเวิร์ก RPC `hix` ครอบคลุมการเข้ารหัส-ถอดรหัสโปรโตคอลสาย การเข้ารหัส Cookie และการกระจายคำขอพร้อมกันฝั่งเซิร์ฟเวอร์ พร้อมเปรียบเทียบกับการใช้งานอ้างอิง `hix` แบบ native ของ Rust

ดูส่วนประกอบหลักได้ที่ [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) และ [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie)

## วิธีการรัน

รัน benchmark แบบ release ภายใต้ Native หรือ Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

รันชุด benchmark ทั้งหมดสำหรับ Native, Wasm-GC และกลุ่มควบคุม Rust พร้อมแสดงสรุป:

```bash
bun ./hix/bench/script/run.js
```

## รายการที่ประเมิน

- `frame_encode_16` / `frame_encode_into_16`: การเข้ารหัสเฟรมการตอบสนองแบบ batch แยกอิสระ และการเข้ารหัสแบบใช้บัฟเฟอร์ร่วม
- `frame_decode_16` / `frame_decode_view_16`: การถอดรหัสเฟรมการตอบสนองแบบ batch ทั้งหมด และการวนซ้ำผ่าน view แบบ zero-copy
- `call_li_roundtrip_8`: การเข้ารหัส-ถอดรหัส `icode` ของคำขอ batch `CallLi` พร้อมการตรวจสอบพารามิเตอร์แบบไป-กลับ
- `b64url_roundtrip_64`: throughput ของการเข้ารหัส-ถอดรหัส base64url สำหรับ Cookie อุปกรณ์
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: การจัดตาราง end-to-end สำหรับการเรียกใช้แบบ unary เดียวครั้งเดียว การเรียกใช้ batch พร้อมกัน และการส่งข้อมูลแบบสตรีมฝั่งเซิร์ฟเวอร์
- `cookie_i_existing`: เวลาครบวงจรของ RPC chain เมื่อติดตั้ง middleware `CookieI` และส่ง Cookie อุปกรณ์ที่ถูกต้องไปด้วย
