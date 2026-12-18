# pg

ໂຄລາຍແອນ PostgreSQL ແບບ asynchronous ທີ່ຂຽນດ້ວຍ MoonBit ພຽງຢ່າງດຽວ, ອີງໃສ່ shared pipeline ແລະ ຊັ້ນການສົ່ງຂໍ້ມູນ ເພື່ອຮອງຮັບ Native ແລະ ເປົ້າໝາຍ Wasm-GC `cloudflare:sockets` ຂອງ Cloudflare Workers.

ຮອງຮັບການຢືນຢັນ SCRAM-SHA-256 / MD5 / ແປ້ນຂໍ້ຄື້ນ, ເຊື່ອມຕໍ່ TLS ໂດຍກົງ ແລະ ສູນເພີ່ມລະດັບ StartTLS, ຂໍ້ຄຶ້ນແບບ pipeline ສາມາດເຮັດພ້ອມກັນໄດ້, ເລຂາທະວີ (transaction) ທີ່ `with_tx` ຈະ rollback ດຽວຕົນເອງ, cache ຂອງ precompile ທີ່ໄວ້ມາຈາກ `@lru.Lru` ທີ່ມີຂະໜາດຄົງທີ່, ການສັບ cache miss ອາດເຮັດ precompile ໃນ round-trip ເທົ່າໜຶ່ງ, ຊ່າງ `LISTEN` / `NOTIFY` ເພື່ອແຈ້ງເຕືອນແບບ asynchronous, ຫຼັງ connection ທີ່ມີຂອບເຂດ (`Pool`) ແລະ ການ failover ຫຼາຍ peer ກ່ຽວຂ້ອງກັບ hedged connection (`PeerClient` ແລະ `ReadOnly`).

## ຕົວຢ່າງການໃຊ້ງານ

ນຳເຂົ້າໃນ `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

ເຊື່ອມຕໍ່ PostgreSQL ແບບ single-node ດ້ວຍ connection string ແລະ ດຳເນີນການ query ແລະ transaction ແບບ concurrent:

```moonbit
// ສ້າງ configuration ດ້ວຍ URI ແລະ ໃຊ້ with_client ເພື່ອຈັດການການປິດໂດຍອັດຕະໂນມັດ
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // ການໃຊ້ pipeline ຮ່ວມກັນໃນ connection ດຽວ ແລະ ການເຮັດ cache hit ຂອງ precompiled statement
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // ທຳອິດເລີ່ມແບບເອກະລັກ: ເມື່ອຟັງຊັນເກີດຂໍ້ຜິດພາດ ຫຼື ຖືກຍົກເລີກແບບ asynchronous, ຈະສົ່ງ ROLLBACK ຜ່ານ protect_from_cancel
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

ເປີດໃຊ້ການ route ແບບ high availability ແລະ ການລອງໃໝ່ສຳລັບ read-only ສຳລັບ node PostgreSQL ຫຼາຍ peer:

```moonbit
// ຮອງຮັບການວິເຄາະ connection string ທີ່ມີຫຼາຍ node ແຍກດ້ວຍຄະແນນ ແລະ ການສ້າງ connection ແບບ hedge
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() ຫໍ່ Executor interface ໄວ້, ເມື່ອການສົ່ງຂໍ້ມູນຂາດຫາຍຈະສະຫຼັບໄປຍັງ node ໃໝ່ ແລະ ລອງໃໝ່ຢ່າງປອດໄພ
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // ການ query ແບບຂຽນຈະບໍ່ຖືກສົ່ງຄືນໂດຍບໍ່ມີການແຈ້ງເຕືອນເມື່ອການເຊື່ອມຕໍ່ຂາດ
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## ການອອກແບບເພື່ອປັບປຸງປະສິດທິພາບ

- ແບ່ງປັນ [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` ເຊື່ອມຕໍ່ໂທດຈຳແບບ full-duplex ທີ່ແບ່ງ micro-batch (`auto_pipeline` ເປີດໄວ້ແລ້ວ, ຮອງຮັບການປັບປຸງ ຫຼື ຕັດຕອນຕາມ `auto_pipeline` ແລະ `auto_pipeline_limit`): ຂໍ້ຄຶ້ນທີ່ເຮັດພ້ອມກັນໃນ connection ເອກະໜຶ່ງຈະຖືກສັບສັນເປັນ micro-batch ແລ້ວຈັບຈັກ, ສິນໃຈຈະຖືກຈັດຮຽງຕາມລຳດັບໃນ Leader-Follower read coroutine
- ການຍົກເລີກ query ແບບ out-of-band ແລະ ການເບິ່ງເຫັນ (observability): `Client` ຈະບັນທຶກ `BackendKeyData` ໃນຂັ້ນຕອນ handshake, ສາມາດສົ່ງ `CancelRequest` ຜ່ານ `cancel_query()` ເພື່ອຍົກເລີກ query ທີ່ແລ້ວໃນ server, ຮອງຮັບ `cancel_on_timeout` ຕັ້ງ schedule ຍົກເລີກ ແລະ `on_query` hook ບັນທຶກເວລາ SQL
- ການນຳເຂົ້າ/ນຳອອກແບບ streaming ຜ່ານ `COPY`: ຮອງຮັບການຂຽນ batch `copy_in` ແລະ ການ output ແບບ callback ຕາມ frame ທີ່ `copy_out` ຜ່ານ exclusive channel, ຮ່າງກັບ bounded pool `Pool` ເພື່ອແຍກ transaction ທີ່ເຮັດພ້ອມກັນ
- Cache precompile ທີ່ໄວ້ມາຈາກ `@lru.Lru`, ການ decode binary ຂອງ result column ແລະ ການເຊື່ອມ single-flight: SQL ທີ່ມີ shape ເຄືອກກັນຈະ cache ໂດຍແບ່ງຕາມ OID ຂອງ parameter ສຳລັບ precompiled handle; ເມື່ອໃສ່ cache ເທື່ອທຳອິດ ຈະ pre-compute `result_formats` ຕາມ `@pg_proto.supports_binary_result`, ເມື່ອ cache hit ຈະຮ້ອງ binary format ລະບາຍ column ທີ່ສາມາດ decode binary ໄດ້ແຕ່ປ່ອຍ text format ກັບ column ທີ່ມີ `type_map` ສະເພາະ ຫຼື column ວັນທີ/ເວລາ; ການເຮັດ cold start ອາດເຮັດ SQL ເຄືອກກັນພ້ອມກັນໄດ້ ໂດຍໃຊ້ `@rt.Waiter` ເພື່ອສັບ precompile ຂໍ້ຄຶ້ນ; ເມື່ອ cache evict ຈະສັບ `Close(S)` message ເຂົ້າໃນ round-trip ຂອງ statement ໃໝ່
- ການປ້ອງກັນ transaction state: ຫ້າບການສົ່ງ `BEGIN`, `COMMIT`, `ROLLBACK` ທີ່ບໍ່ຢູ່ໃນ `with_tx`; ຖ້າເກີດ exception ໃນ `with_tx` ຫຼື ຖືກຍົກລັດຈາກ `@rt.race` ຈາກພາຍນອກ, ຈະສົ່ງ `ROLLBACK` ໃນ non-cancelable section

## ລາຍລະອຽດ API

### ການຕັ້ງຄ່າ ແລະ client ເອກະໜຶ່ງ

- `Config::from_url(url)`: ຕີຄ່າ connection string ຂອງ `postgres://` / `postgresql://`, ຮອງຮັບ `sslmode` (`prefer` / `allow` ຕັ້ງ `tls_optional`, ຖ້າ server ຍືນຕົກ TLS ຈະ fallback ເປັນ plaintext; `require` / `verify-*` ຕ້ອງການ TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` ແລະ `auto_pipeline`; `Config` ຮອງຮັບເພີ່ມ `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` ແລະ `dialer` ຕັ້ງ
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: struct ສຳລັບ notification ແບບ asynchronous, ປະກອບມີ `pid`, `channel`, `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: bounded async connection pool ທີ່ອາໄສ semaphore, ຮອງຮັບ `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` ແລະ ຕັ້ງ `Executor`
- `Executor`, `Tx`, `QueryResult`, `Row`: ຜູ້ປະຕິບັດ `Executor` ຕ້ອງໃຫ້ແບ່ງແຍກພຽງ `query` ແລະ `simple_query`, ສ່ວນ `query_one` ແລະ `exec` ຈະມີການປະຕິບັດເບື້ອຍໂດຍອີງໃສ່ `query`

### ຕຸລະແບບຄ່າງສູງສະໝັກກັນ ແລະ ຊະນິດຄວາມຜິດພາດ

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: ໂດຍຜ່ານ `node : Config` ຮ່ວມໃຊ້ແບບ config ສຳລັບໜຶ່ງ node, ຮວມກັບກຸ່ມ peer nodes ແລະ ບາລະມິຕີ backoff, hedging ໂດຍການຄວບຄຸມຈາກ [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: ປະຕິບັດ `Executor` ສຳລັບການສົ່ງທາງແບບຖ້ອຍ ແລະໃຫ້ `query_scalar`, ເພື່ອໃຫ້ logic ແບບ repository ສະຫຼັບ peer nodes ແບບຖ້ອຍ ຫຼື instance ຫຼັກດຽວກັນ
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`, ໃຫ້ `is_transport()` ແລະ `message()` ວິທີ

ວິທີແບບພື້ນຖານການຕັ້ງແຕ່ງ ແລະ ແກະຕັ້ງ ເຫັນໄດ້ໃນ [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## ການທົດສອບໃນ container ສະຖານທິບດ

ໃນກອງນີ້ມີປະສົບການທົດສອບ PostgreSQL SCRAM-SHA-256 ສອງ nodes, ເຫັນໄດ້ໃນ [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). ຕັ້ງຄ່າ `ANYDB_LIVE_DOCKER=1` ແລ້ວໃຊ້ `moon test --target native pg` ເພື່ອປະຕິບັດການທົດສອບ integration ແບບ end-to-end ໃນ database ຕົວຈິງ.
