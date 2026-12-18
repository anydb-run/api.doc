# peer

ไลบรารีจัดการการเชื่อมต่อแบบ High Availability ทั่วไปที่รองรับโหนด peer-to-peer หลายโหนด ให้บริการเลือกกลยุทธ์การกระจายโหลด การตัดวงจรแบบ exponential backoff การรวมการเชื่อมต่อใหม่แบบ single-flight การสร้างการเชื่อมต่อแบบสลับกันเพื่อแข่งขัน (hedging) และการสลับผู้ให้บริการที่ปลอดภัยตามหลัก idempotency。

เหมาะสำหรับสถานการณ์ที่มีโหนด PostgreSQL, Valkey หรือโหนดเซิร์ฟเวอร์แบบ stateless อื่นๆ หลายโหนด โดยแยกการจัดการการเชื่อมต่อออกจากกลยุทธ์ความปลอดภัยในการอ่าน-เขียน: จะดำเนินการเชื่อมต่อใหม่และลองใหม่อีกครั้งเฉพาะเมื่อฝั่งผู้เรียกใช้ระบุอย่างชัดเจนว่าการดำเนินการเป็นแบบ idempotent (`retry=true`) และสาเหตุความล้มเหลวมาจากการตัดขาดของชั้นการส่งข้อมูลเท่านั้น เพื่อหลีกเลี่ยงการส่งคำสั่งเขียนซ้ำโดยไม่รู้ตัว。

## ตัวอย่างการใช้งาน

นำเข้าใน `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

กำหนดค่ารายการโหนด peer-to-peer กลยุทธ์การหมุนเวียนแบบถ่วงน้ำหนักที่ราบรื่น และความล่าช้าแบบสลับกันเพื่อแข่งขัน (hedging):

```moonbit
// แยกสตริงโหนด peer-to-peer (หากไม่ได้ระบุพอร์ตไว้อย่างชัดเจน จะใช้ default_port)
let p1 = @peer.Peer::parse("10.0.0.1:6379", default_port=6379, weight=2)
let p2 = @peer.Peer::parse("10.0.0.2", default_port=6379, weight=1)

let conf = @peer.PeerConfig(
  [p1, p2],
  balance=@peer.Balance::RoundRobin,
  hedge_ms=50,
)
let mgr = @peer.PeerManager::connect(
  conf,
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  peer => open_backend(peer),
)
defer mgr.close()

// เปิดใช้ retry=true เฉพาะการดำเนินการแบบอ่านอย่างเดียวหรือแบบ idempotent อนุญาตให้สลับไปยังโหนดถัดไปเพื่อลองใหม่หลังการเชื่อมต่อขาดหาย
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## อัลกอริทึมและประสิทธิภาพ

- การกระจายโหลด: `Order` รองรับเส้นทางเร็วที่ข้ามการเรียงลำดับเมื่อมีน้ำหนักเท่ากันและไม่มีโหนดที่อยู่ในช่วงลดความเร็ว; `RoundRobin` ดำเนินการหมุนเวียนแบบถ่วงน้ำหนักที่ราบรื่นพร้อมเส้นทางเร็วคงที่สำหรับโหนดเดียว โดยกระจายปริมาณการใช้งานที่มีน้ำหนักสูงอย่างสม่ำเสมอตามลำดับชั้นความสำคัญ; `Random` สุ่มตัวอย่างโดยอิงจากการสะสมน้ำหนักที่ไม่ใช่ศูนย์
- การลดความเร็วแบบ exponential backoff: หลีกเลี่ยงโหนด peer-to-peer ที่ล้มเหลวต่อเนื่องโดยใช้เวลาลดความเร็วที่เพิ่มขึ้นเป็นเท่าตัว มีขีดจำกัดสูงสุดตามที่กำหนดโดย `max_cooldown_ms` และจะรีเซ็ตตัวนับเวลาลดความเร็วเมื่อเชื่อมต่อสำเร็จอีกครั้ง
- การสร้างการเชื่อมต่อแบบสลับกันเพื่อแข่งขัน (hedging): เมื่อ `hedge_ms` มีค่าเป็นบวก หากการโทรออกหลักยังไม่สามารถสร้างการเชื่อมต่อได้เกินเกณฑ์ที่กำหนด จะเริ่มดึงโหนดสำรองขึ้นมาแข่งขันเพื่อสร้างการเชื่อมต่อล่วงหน้า โหนดที่สำเร็จก่อนจะเข้าควบคุมการเชื่อมต่อและยกเลิกสาขาที่ทำงานช้ากว่า
- การเชื่อมต่อใหม่แบบ single-flight พร้อมกัน: ใช้ [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) ซ้ำ เมื่อคอรูทีนหลายตัวกระทำการเชื่อมต่อใหม่พร้อมกัน จะรวมเป็นสร้างการเชื่อมต่อเพียงครั้งเดียวโดยอัตโนมัติ

## คำอธิบายอินเทอร์เฟซ

### การแยกส่วนโหนดและกลยุทธ์การเลือก

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: กำหนดและแยกส่วนโหนด peer-to-peer เป็นชุด รองรับรูปแบบ IPv4, โดเมนเนม และ `[IPv6]:port`
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### การสร้างการเชื่อมต่อแบบ hedging และตัวจัดการการเชื่อมต่อ

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: ชุดโหนด peer-to-peer และการกำหนดค่าการลดความเร็วและ hedging
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: สร้างการโทรออกตามลำดับที่เลือกจาก `PeerSet` หรือสร้างการโทรออกพร้อมกันแบบ hedging
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`：`InvalidPeerConfig(String)`、`NoAvailablePeer(String)`、`PeerClosed`，พร้อมเมธอด `message()`

## ทดสอบคอนเทนเนอร์ภายในเครื่อง

สามารถใช้การกำหนดค่าคอนเทนเนอร์ในไดเรกทอรีเพื่อจำลองการหยุดทำงานของโหนดและการสลับแบบเรียลไทม์ ดูที่ [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml)
