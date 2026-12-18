# conn

ເຄື່ອງໃຈການເຊື່ອມຕໍ່ພື້ນຖານທີ່ແບ່ງປັນລະຫວ່າງ PostgreSQL ແລະ Valkey, ໃຫ້ບໍລິການ pipeline ໂມດ full-duplex ທີ່ລວມ micro-batch ແບບ Leader-Follower, ເຂື່ອງ connection cache ຕາມ key ທີ່ສ້າງເຊື່ອມຕໍ່ໂດຍ single-flight ແລະ connection pool ຂອບເຂດ semaphore.

ຈັບສະເພາະການອ່ານ-ຂຽນ socket full-duplex, ການລວມຂຽນ async, ການ flush ບັນດາຂໍ້ມູນຜ່ານ `@rt.pause()`, ການ decode ແລະ ລະບາຍ response ແບບ Leader-Follower, ການ skip ການຍົກເລີກແບບ concurrent ແລະ ການ gate transaction ທີ່ດຶດເອົາໂດຍດຽວ ໃນ package ດຽວກັນ, ເພື່ອໃຫ້ protocol client ລະດັບເທິນັ້ນໃສ່ການ parse ເຟມ ແລະ ຊັ້ນຄວາມໝາຍ. ຊັ້ນຫຼັງ sliding streaming read buffer `ReadBuf` ຢູ່ [buf](https://github.com/anydb-run/api/tree/main/buf).

## ຕົວຢ່າງການໃຊ້

ໃຊ້ໃນ `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

ສ້າງ pipeline ໂມດ full-duplex ທົ່ວໄປຜ່ານ transport layer ແລະ protocol codec adapter, ແລະ ໃຊ້ connection ເຊັນໃນ connection pool ຕາມ address ຂອງ node:

```moonbit
// ຕັ້ງ Codec ເພື່ອປັບໃຫ້ສອດຄ່ອງກັບ protocol ຂອງ request ແລະ response frame stream
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// ຮູບແບບ full-duplex concurrent, ທາງໃນ auto ລວມ micro-batch ຂໍ້ຮ້ອງຂໍ້ທີ່ຢູ່ໃກ້ກັນເປັນການຂຽນດຽວ
let reply = pipe.execute(wire_bytes, req)

// ກັບ connection ຕາມ address, ການເຊື່ອມຕໍ່ທຳອິດແບບ concurrent auto ລວມເປັນ single-flight
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## ການອອກແບບ ແລະ ຄຸນສົມບູນ

- ການລວມຂຽນ micro-batch: ພາຍໃຕ້ write mutex, ກ່ອນອື່ນກັບ frame ທີ່ຈະສົ່ງ ແລະ ໃຊ້ `@rt.pause()` ເພື່ອໃຫ້ current microtask scheduling slice, ລວມຂໍ້ມູນທີ່ concurrent coroutine ໃນລຳດັບດຽວກັນສົ່ງເປັນການຂຽນດຽວ, ຂອບເຂດສູງສຸດຖືກກຳນົດໂດຍ `WRITE_COALESCE_LIMIT`, ຫຼຸດການກັບຄືນ syscall ແລະ edge runtime interaction
- Leader-Follower read convergence: ທຸກເວລາໃຫ້ສະເພາະ coroutine ຜູ້ນຳໜຶ່ງຊື່ອໜຶ່ງອ່ານ transport stream, ລຳດັບຕໍ່ໄປໂທດໃຫ້ request ເບື້ອງຕົ້ນ ຫຼື skip request ທີ່ຍົກເລີກແລ້ວ, ວາກຕໍ່ຫຼັງຈັດການ ຫຼື ຕົກຂອບ, ຫຼີ້ນໄພ reader concurrent ຈັບໆ ແລະ pipe misalignment
- Transaction exclusive gate: `with_exclusive` block request ທຸກແຜນ concurrent ທີ່ຕໍ່ໄປ ຈົນກະທັ່ງ transaction ຫຼື batch operation ຈັບຕົວ, ປ້ອງກັນ coroutine ອື່ນຂຽນຂໍ້ມູນຊະກື້ງ transaction stream

## ການອະທິບາຍ interface

### Protocol adapter ແລະ full-duplex pipeline

- `Codec[Req, Resp]` ແລະ `StepResult[Resp]`: ຜ່ານ `feed`, `step`, `on_fatal` ຫ້າຍ input binary chunk ກັບ request completion check ຂອບເຂດ; `StepResult` ລວມ `NeedMore`, `Done(Resp)`, `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: ສ້າງ full-duplex connection pipeline
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: ສົ່ງ byte slice ຫຼື ຂຽນໂດຍກົງ shared `@buf.ByteBuf` ແລະ ຢູ່ response
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: transaction exclusive gate, single-step pump ວາງ frame, ແລະ ຢູ່ write queue idle
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: pipeline state check ແລະ failure convergence

### Connection pool ແລະ error classification

- `Pool(is_closed~, close_conn~, closed_error~)`: key single-flight reuse connection pool, ໃຫ້ `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()`, `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: bounded borrow-returned connection pool ຜ່ານ semaphore, ເຫຼືອ healthy check ແລະ `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()`, `close()`
- `classify_error(err)` ແລະ `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): ຈັດ error ພື້ນຖານເປັນ error ຄົມມູນສະເພາະໆ

ແຫຼ່ງ code ແລະ test ເບິ່ງ [conn](https://github.com/anydb-run/api/tree/main/conn).
