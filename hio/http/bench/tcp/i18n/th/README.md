# http/bench/tcp

เกณฑ์เปรียบเทียบปริมาณงานของเซิร์ฟเวอร์ TCP แบบ loopback สำหรับ HTTP/1.1 ซึ่งเปรียบเทียบประสิทธิภาพของเซิร์ฟเวอร์ที่พัฒนาขึ้นเอง [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) กับ `moonbitlang/core/async/http` ของทางการ ภายใต้การทดสอบแรงกดดันแบบ concurrent ผ่าน loopback บนเครื่องเดียวกัน

ดูเกณฑ์เปรียบเทียบระดับหน่วยความจำได้ที่ [http/bench](https://github.com/anydb-run/api/tree/main/http/bench)

## วิธีการรัน

เกณฑ์เปรียบเทียบนี้รองรับเฉพาะเป้าหมาย Native เท่านั้น สามารถรันได้โดยตรงหรือใช้สคริปต์สรุปผลเพื่อแสดงการเปรียบเทียบปริมาณงาน:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## รายการที่ประเมิน

- `tcp_get_c1_300`: การส่งคำขอ `GET /health` ต่อเนื่องผ่านการเชื่อมต่อแบบคงอยู่เพียงหนึ่งเดียว
- `tcp_get_c16_1600`: การส่งคำขอ `GET /health` ผ่านการเชื่อมต่อแบบคงอยู่หลายช่องทางพร้อมกัน
- `tcp_put128_c16_1600`: การส่งคำขอ echo `PUT /echo` ที่มี payload ขนาด 128 ไบต์ ผ่านการเชื่อมต่อแบบคงอยู่หลายช่องทางพร้อมกัน
