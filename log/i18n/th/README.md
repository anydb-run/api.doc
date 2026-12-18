# log

ไลบรารีลอบแบบมีโครงสร้างข้ามแพลตฟอร์ม (รองรับ `native`, `wasm`, `wasm-gc`, `js`) ไม่ขึ้นกับแพ็กเกจภายในใด ๆ ค่าเวลาที่ใช้วัดเป็นมิลลิวินาทีโดยทศนิยม 1 ตำแหน่ง (เช่น `ms=0.3`) รองรับกรองตามขอบเขตโมดูล การแจ้งเตือนอัตโนมัติเมื่อ request/query ช้า และรวมการทำงานกับ HTTP, `hix` RPC, PostgreSQL และ Valkey แบบไร้รอยต่อ

## คุณสมบัติหลัก

- **การส่งออกที่ปลอดภัยข้ามแพลตฟอร์ม**: `native`/`js` ส่งออกสู่ standard output โดยค่าเริ่มต้น ส่วน `wasm`/`wasm-gc` เป็น implementation ว่างโดยค่าเริ่มต้น (เพื่อหลีกเลี่ยงการนำเข้า `spectest`); ใน Cloudflare Workers จะถูก mount โดย [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) ให้ใช้ `console.debug`/`log`/`warn`/`error` ของ host
- **รูปแบบเวลาที่ใช้ร่วมกัน (ms, ทศนิยม 1 ตำแหน่ง)**: ใช้ `@exec.now_us()` และ `@log.us_to_ms(...)` ในการวัดเวลาแบบ monotonic ระดับไมโครวินาที แล้ว `@log.ms` และ `format_ms` จะ render เป็นค่ามิลลิวินาทียศนิยม 1 ตำแหน่ง (เช่น `ms=0.3`, `ms=12.0`)
- **รองรับสองรูปแบบ**: รองรับ `Text` ที่คนอ่านได้ (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) และ `Json` แบบบรรทัดเดียว (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`)
- **ระดับขอบเขตและค่า threshold สำหรับความช้า**: รองรับ `Level` ระดับ global (`Debug` / `Info` / `Warn` / `Error` / `Off`), ควบคุมแยกตามขอบเขตด้วย `set_scope_level`, และตั้งค่า `set_slow_ms` หรือตัวแปร environment (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`)
- **การบันทึกจุดตามเส้นทางเต็มโดยอัตโนมัติ**:
  - **HTTP**: `@mw.TraceLog::with_log()` บันทึก `[http]` method ของ request (`GET`/`PUT`/`POST` ฯลฯ), path, query string, status code, `ok`, IP ของ client และเวลาที่ใช้ `ms` โดยอัตโนมัติ
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()` ร่วมกับ `hix/gen` บันทึก `[rpc]` ชื่อ function, ID ของการเรียก, พารามิเตอร์ request หลัง decode (`#derive(Debug)`), สถานะและ status code ของ response, error ทางธุรกิจ, `ok` และเวลาที่ใช้ `ms` โดยอัตโนมัติ
  - **PostgreSQL**: `@pg` บันทึก `[pg]` node, ชื่อฐานข้อมูล, SQL, รายการพารามิเตอร์, `ok`, error และเวลาที่ใช้ `ms` โดยอัตโนมัติ
  - **Valkey**: `@vk` บันทึก `[vk]` node, คำสั่งหรือ pipeline summary, พารามิเตอร์ (ทำ password ของ `AUTH` และ `HELLO ... AUTH` เป็น `"***"` โดยอัตโนมัติ), `ok`, error และเวลาที่ใช้ `ms` โดยอัตโนมัติ

## เริ่มต้นอย่างรวดเร็ว

```moonbit
// เริ่มต้นโค้ด (ระดับเริ่มต้นเป็น Off เพื่อไม่ให้กระทบต่อการทดสอบและ benchmark)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// หรือเริ่มจากตัวแปร environment (เช่น LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
