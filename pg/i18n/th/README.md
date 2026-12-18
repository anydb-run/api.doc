# pg

ไคลเอนต์ PostgreSQL แบบอะซิงโครนัสที่พัฒนาด้วย MoonBit ล้วน รองรับเป้าหมาย Wasm-GC สำหรับ Native และ Cloudflare Workers `cloudflare:sockets` ผ่าน shared pipeline และชั้นการส่งข้อมูล

รองรับการยืนยันตัวตนแบบ SCRAM-SHA-256 / MD5 / ข้อความธรรมดา, การอัปเกรดเป็น Direct TLS และ StartTLS, คำขอผ่าน pipeline แบบพร้อมกัน, `with_tx` ธุรกรรมแบบ exclusive ที่ rollback อัตโนมัติ, แคชคำสั่งที่คอมไพล์ล่วงหน้าขนาดคงที่โดยใช้ `@lru.Lru`, การรวมคำสั่งคอมไพล์ล่วงหน้าที่ไม่พบในแคชเหลือเพียงการส่งไปกลับครั้งเดียว, ช่องทางแจ้งเตือนอะซิงโครนัส `LISTEN` / `NOTIFY`, connection pool แบบมีขีดจำกัด (`Pool`) รวมถึงการ failover และการสร้างการเชื่อมต่อแบบ hedging ระหว่าง peer หลายตัว (`PeerClient` และ `ReadOnly`)

## ตัวอย่างการใช้งาน

นำเข้าใน `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

เชื่อมต่อกับ PostgreSQL แบบ single-node ผ่าน connection string และดำเนินการคิวรีพร้อมกันรวมถึงธุรกรรม:

```moonbit
// สร้างการกำหนดค่าจาก URI และใช้ with_client เพื่อจัดการการปิดโดยอัตโนมัติ
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // ใช้ pipeline ร่วมกันและดึงจากแคชคำสั่งที่คอมไพล์ล่วงหน้าภายใน connection เดียวกัน
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // ธุรกรรมแบบ exclusive: เมื่อฟังก์ชันเกิดข้อผิดพลาดหรือถูกยกเลิกแบบอะซิงโครนัส จะส่ง ROLLBACK ผ่าน protect_from_cancel
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

เปิดใช้งานการกำหนดเส้นทางแบบ high availability และการลองใหม่สำหรับการอ่านอย่างเดียวสำหรับโหนด PostgreSQL หลายตัว:

```moonbit
// รองรับการแยกส่วน connection string ที่คั่นด้วยจุลภาคและสร้างการเชื่อมต่อแบบ hedging
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() ห่อหุ้มอินเทอร์เฟซ Executor ซึ่งจะสลับไปยังโหนดอื่นและลองใหม่อย่างปลอดภัยเมื่อการส่งข้อมูลขาดหาย
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // คิวรีแบบเขียนจะไม่ส่งซ้ำโดยเงียบๆ เมื่อการเชื่อมต่อขาดหาย
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## การออกแบบเพื่อเพิ่มประสิทธิภาพ

- แชร์ [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` สำหรับรวมไมโครแบตช์แบบ full-duplex (`auto_pipeline` เปิดใช้งานโดยค่าเริ่มต้น รองรับการใช้ `auto_pipeline` และ `auto_pipeline_limit` เพื่อปรับแต่งหรือปิดใช้งาน): คำขอที่เกิดขึ้นพร้อมกันบนการเชื่อมต่อเดียวกันจะถูกจัดกลุ่มเป็นไมโครแบตช์ก่อนส่ง และผลลัพธ์จะถูกจัดเรียงตามลำดับภายในคอร์รูตินสำหรับอ่านแบบ Leader-Follower
- การยกเลิกคิวรีนอกสายและความสามารถในการสังเกตการณ์: `Client` จะบันทึก `BackendKeyData` ในขั้นตอน handshake และสามารถใช้ `cancel_query()` ส่ง `CancelRequest` เพื่อยุติคิวรีที่ช้าบนฝั่งเซิร์ฟเวอร์ รองรับการยกเลิกตามเวลาด้วย `cancel_on_timeout` และฮุก `on_query` สำหรับบันทึกเวลาที่ใช้ในการรัน SQL
- การนำเข้าและส่งออกแบบสตรีมด้วย `COPY`: รองรับ `copy_in` สำหรับเขียนข้อมูลจำนวนมาก และ `copy_out` สำหรับส่งผลลัพธ์แบบเรียกกลับทีละเฟรม ผ่านช่องทางแบบ exclusive ที่ซิงโครไนซ์ พร้อมแยกธุรกรรมที่เกิดขึ้นพร้อมกันด้วย connection pool แบบมีขอบเขต `Pool`
- แคชคำสั่งที่คอมไพล์ล่วงหน้าด้วย `@lru.Lru` การถอดรหัสคอลัมน์ผลลัพธ์แบบไบนารี และการกำจัดคำขอด่วนซ้ำแบบ single-flight: SQL ที่มีโครงสร้างเดียวกันจะถูกแคช handle ของคำสั่งที่คอมไพล์ล่วงหน้าโดยแบ่งตาม OID ของพารามิเตอร์ เมื่อเพิ่มเข้าแคชเป็นครั้งแรก จะคำนวณ `result_formats` ล่วงหน้าตาม `@pg_proto.supports_binary_result` เมื่อใช้ข้อมูลจากแคชในการรัน คอลัมน์ที่สามารถถอดรหัสไบนารีได้โดยตรงจะร้องขอผลลัพธ์ในรูปแบบไบนารี ส่วนคอลัมน์ที่ใช้ `type_map` แบบกำหนดเองหรือคอลัมน์วันที่/เวลาจะยังคงใช้รูปแบบข้อความ เมื่อมี SQL เดียวกันเกิดขึ้นพร้อมกันในช่วง cold start จะใช้ `@rt.Waiter` เพื่อรวมคำขอคอมไพล์ล่วงหน้าเข้าด้วยกัน และเมื่อข้อมูลในแคชถูกกำจัดออก จะรวมข้อความ `Close(S)` เข้ากับการส่งไป-กลับเพียงครั้งเดียวของคำสั่งใหม่
- การปกป้องสถานะธุรกรรม: ป้องกันการส่ง `BEGIN`, `COMMIT`, `ROLLBACK` แบบเปล่านอกเหนือจาก `with_tx` หากเกิดข้อยกเว้นภายใน `with_tx` หรือมีการยกเลิกจากภายนอกผ่าน `@rt.race` จะส่ง `ROLLBACK` กลับในพื้นที่ที่ไม่สามารถยกเลิกได้

## คำอธิบายอินเทอร์เฟซ

### การกำหนดค่าและไคลเอ็นต์แบบ standalone

- `Config::from_url(url)`: การวิเคราะห์สตริงการเชื่อมต่อ `postgres://` / `postgresql://` รองรับ `sslmode` (`prefer` / `allow` จะตั้งค่า `tls_optional` และจะกลับไปใช้ plaintext หากเซิร์ฟเวอร์ปฏิเสธ TLS ส่วน `require` / `verify-*` บังคับใช้ TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` และ `auto_pipeline` นอกจากนี้ `Config` ยังรองรับการกำหนดค่า `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` และ `dialer`
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: โครงสร้างข้อมูลสำหรับการแจ้งเตือนแบบอะซิงโครนัส ประกอบด้วย `pid`, `channel`, `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: connection pool แบบอะซิงโครนัสที่มีขอบเขตและใช้ semaphore รองรับ `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` และ implements `Executor`
- `Executor`, `Tx`, `QueryResult`, `Row`: ผู้พัฒนา `Executor` เพียงแค่ต้องให้บริการ `query` และ `simple_query` ส่วน `query_one` และ `exec` จะมีการใช้งานเริ่มต้นโดยอิงจาก `query`

### ไคลเอนต์แบบ peer ที่พร้อมใช้งานสูงและประเภทข้อผิดพลาด

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: นำเทมเพลตการกำหนดค่าสำหรับโหนดเดียวกลับมาใช้ผ่าน `node : Config` และรวมเข้ากับชุดโหนด peer พร้อมพารามิเตอร์การหน่วงเวลาและการป้องกันความเสี่ยง โดยมีการจัดการโดย [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: สร้าง `Executor` สำหรับการกำหนดเส้นทางแบบอ่านอย่างเดียว และให้บริการ `query_scalar` เพื่อให้ตรรกะของคลังข้อมูลสามารถสลับไปใช้โหนดรองแบบ peer หรืออินสแตนซ์เดียวกับโหนดหลักได้
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed` พร้อมเมธอด `is_transport()` และ `message()`

สำหรับการเข้ารหัสและถอดรหัสโปรโตคอลระดับลึก โปรดดู [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto)

## การทดสอบด้วยคอนเทนเนอร์ในเครื่อง

ในไดเรกทอรีมีสภาพแวดล้อมการทดสอบ PostgreSQL SCRAM-SHA-256 แบบสองโหนดอยู่ โปรดดู [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml) ตั้งค่า `ANYDB_LIVE_DOCKER=1` แล้วรัน `moon test --target native pg` เพื่อดำเนินการทดสอบการรวมระบบแบบ end-to-end กับฐานข้อมูลจริง
