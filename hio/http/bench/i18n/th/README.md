# http/bench

ชุดไมโครเบนช์มาร์กสำหรับองค์ประกอบพื้นฐานของโปรโตคอล HTTP, ไปป์ไลน์มิดเดิลแวร์ และการทำพายน์ไลน์ของบริการ HTTP/1.1 เพื่อวัดเวลาในการแยกส่วนหัวคำขอ การจัดเส้นทาง และการประมวลผลเชื่อมต่อผ่านไประบบไปป์ไลน์หน่วยความจำ

ครอบคลุม [http/base](https://github.com/anydb-run/api/tree/main/http/base)、[http/srv](https://github.com/anydb-run/api/tree/main/http/srv)、[http/mw](https://github.com/anydb-run/api/tree/main/http/mw) และ [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) ส่วนการเปรียบเทียบ TCP แบบ loopback จริง ดูได้ที่ [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp)

## วิธีใช้งาน

รันไมโครเบนช์มาร์ก HTTP ระดับหน่วยความจำบน Native หรือ Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

รันไมโครเบนช์มาร์ก Native, Wasm-GC และการทดสอบเปรียบเทียบ TCP loopback ด้วยคำสั่งเดียว:

```bash
bun ./http/bench/script/run.js
```

## รายการทดสอบ

- `headers_get_set_64`: การค้นหา ตั้งค่า และลบ `Headers` แบบไม่แยกตัวพิมพ์
- `cookie_get_multi_64`: `@base.cookie_get` ดึงฟิลด์ที่ระบุจากส่วนหัว `Cookie` แบบหลายคู่คีย์-ค่า
- `router_mw_put_16`: การจัดเส้นทาง `PUT` ผ่าน `Router` ซึ่งเข้า.Stack มิดเดิลแวร์ `Cors`, `RealIp` และ `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`: การประมวลผลคำขอ `GET` และ `PUT` แบบ HTTP/1.1 pipelined ผ่าน `@h1.serve_conn` บนไประบบไปป์ไลน์หน่วยความจำ
