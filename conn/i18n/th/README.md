# conn

เอนจินการเชื่อมต่อระดับล่างที่ใช้ร่วมกันระหว่าง PostgreSQL และ Valkey ให้บริการท่อดูเพล็กซ์เต็มรูปแบบแบบไมโครแบตช์ Leader-Follower พูลแคชการเชื่อมต่อแบบ single-flight ตามคีย์ และพูลการเชื่อมต่อแบบเซมอฟอร์ที่มีขีดจำกัด。

รวมการอ่านเขียนซ็อกเก็ตแบบดูเพล็กซ์เต็มรูปแบบ การรวมการเขียนแบบอะซิงโครนัส การ flush ชุดข้อมูลด้วย `@rt.pause()` การแยกส่วนและกระจายการตอบสนองแบบ Leader-Follower การข้ามคำขอที่ถูกยกเลิกพร้อมกัน และเกตควบคุมธุรกรรมแบบ exclusive ไว้ในแพ็กเกจเดียวกัน เพื่อให้ไคลเอนต์โปรโตคอลระดับบนมุ่งเน้นเฉพาะการแยกเฟรมและเลเยอร์ความหมาย บัฟเฟอร์อ่านแบบสตรีมเลื่อนระดับล่าง `ReadBuf` ตั้งอยู่ที่ [buf](https://github.com/anydb-run/api/tree/main/buf)

## ตัวอย่างการใช้งาน

นำเข้าใน `moon.pkg`：

```moonbit
import {
  "anydb/api/conn",
}
```

สร้างท่อดูเพล็กซ์เต็มรูปแบบแบบสากลจากเลเยอร์การส่งและอะแดปเตอร์เข้ารหัสโปรโตคอล และนำการเชื่อมต่อกลับมาใช้ใหม่ตามที่อยู่โหนดในพูลการเชื่อมต่อ：

```moonbit
// ปรับโปรโตคอลสตรีมเฟรมคำขอและคำตอบผ่าน Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// ดำเนินการพร้อมกันแบบดูเพล็กซ์เต็มรูปแบบ ภายในจะรวมการเขียนคำขอที่อยู่ติดกันเป็นไมโครแบตช์อัตโนมัติ
let reply = pipe.execute(wire_bytes, req)

// แคชการเชื่อมต่อตามที่อยู่ และการเชื่อมต่อครั้งแรกพร้อมกันจะรวมเป็น single-flight อัตโนมัติ
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## การออกแบบและประสิทธิภาพ

- การรวมการเขียนแบบไมโครแบตช์：เมื่อเข้าสู่ mutex ของการเขียน จะแคชเฟรมที่รอส่งก่อนแล้วใช้ `@rt.pause()` ปล่อยควอนตัมการจัดตารางไมโครทาสก์ปัจจุบัน จากนั้นรวมข้อความที่โคโอร์ทีนพร้อมกันในรอบเดียวกันส่งเข้ามาเป็นการเขียนเพียงครั้งเดียว มีขีดจำกัดสูงสุดตาม `WRITE_COALESCE_LIMIT` เพื่อลดการเรียกใช้ระบบและการไปกลับกับรันไทม์แบบเอดจ์
- การรวมการอ่านแบบ Leader-Follower：ในขณะใดขณะหนึ่งจะมีเพียงโคโอร์ทีนผู้นำหนึ่งตัวที่อ่านสตรีมการส่ง แล้วส่งต่อให้คำขอหัวแถวหรือข้ามคำขอที่ถูกยกเลิกแล้ว และปลุกผู้รอรายถัดไปก่อนสิ้นสุดหรือออกจากการทำงาน เพื่อหลีกเลี่ยงการแย่งชิงของผู้อ่านพร้อมกันและการจัดแนวท่อผิดพลาด
- เกตควบคุมธุรกรรมแบบ exclusive：`with_exclusive` จะบล็อกคำขอพร้อมกันทั่วไปที่ตามมาจนกว่าธุรกรรมหรือการดำเนินการแบบแบตช์จะเสร็จสิ้น เพื่อป้องกันไม่ให้การเขียนจากโคโอร์ทีนอื่นปนเข้ามาในสตรีมธุรกรรม

## คำอธิบายอินเทอร์เฟซ

### อะแดปเตอร์โปรโตคอลและท่อดูเพล็กซ์เต็มรูปแบบ

- `Codec[Req, Resp]` และ `StepResult[Resp]`：แยกการรับข้อมูลไบนารีที่แบ่งเป็นส่วนๆ ออกจากการตัดสินว่าคำขอสิ้นสุดแล้วหรือไม่ผ่าน `feed`、`step`、`on_fatal`；`StepResult` ประกอบด้วย `NeedMore`、`Done(Resp)`、`Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`：สร้างท่อการเชื่อมต่อแบบดูเพล็กซ์เต็มรูปแบบ
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`：ส่ง byte slice หรือเขียนโดยตรงลงใน `@buf.ByteBuf` ที่ใช้ร่วมกันแล้วรอการตอบสนอง
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`：เกตควบคุมธุรกรรมแบบ exclusive การดึงและดันเฟรมทีละขั้นตอน และการรอให้คิวการเขียนว่าง
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`：สอบถามสถานะท่อและจัดการความล้มเหลว

### พูลการเชื่อมต่อและการจำแนกประเภทข้อผิดพลาด

- `Pool(is_closed~, close_conn~, closed_error~)`：พูลการเชื่อมต่อแบบ single-flight ตามคีย์ มี `acquire(key, open)`、`get_if_live(key)`、`invalidate(key)`、`close_all()`、`is_closed()`、`length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`：พูลการเชื่อมต่อแบบยืม-คืนที่มีขีดจำกัดโดยใช้เซมอฟอร์ รองรับการตรวจสอบความสมบูรณ์เมื่อคืน และ `with_conn(f)`、`idle_count()`、`total_count()`、`is_closed()`、`close()`
- `classify_error(err)` และ `ErrKind`（`Closed`、`Timeout`、`Transport(String)`、`Other`）：จำแนกข้อผิดพลาดระดับล่างให้เป็นหมวดหมู่ข้อผิดพลาดที่เป็นมาตรฐานเดียวกัน

ดูซอร์สโค้ดและบททดสอบได้ที่ [conn](https://github.com/anydb-run/api/tree/main/conn)
