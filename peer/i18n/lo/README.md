# peer

ຕະຫຼາດການຈັດການການເຊື່ອມຕໍ່ຄວາມທົນທານສູງໃຊ້ໄດ້ທົ່ວໄປສຳລັບ peer ຫຼາຍຊ່າງ ທີ່ໃຫ້ການເລືອກຍຸດການແຈກຢາຍໂຫຼດ, ການຫຼັງລັບເລຂາຍະໄລກັບ circuit breaker, ການປະສານການເຊື່ອມໃ໌ແບບ single-flight, ການແຂ່ງກັນສ້າງການເຊື່ອມຕໍ່ແບບຂ້າມລຽງ ແລະ ການປ່ຽນໄປຍຸດແບບ idempotent-safe

ສະໝາມກັບສະຖານະການທີ່ມີໂນດ server peer ຫຼາຍຊ່າງຂອງ PostgreSQL, Valkey ຫຼື ໂນດ stateless ອື່ນໆ ໂດຍແຍກການຈັດການການເຊື່ອມຕໍ່ອອກຈາກນະໂຍບາຍຄວາມປອດໄພການອ່ານ-ຂຽນ: ເຮັດໃຫ້ການເຊື່ອມໃ໌ ແລະ ຟອງເລີ່ມໃໄດ້ເມື່ອຜູ້ເອີ້ນໄດ້ໝາຍໄວ້ຊັດເຈນວ່າການເຄື່ອນໄຂແມ່ນ idempotent (`retry=true`) ແລະ ເຫດຜົນການເຫຼວແມ່ນການປິດຂອງ transport layer ເທົ່ານັ້ນ ເພື່ອປ້ອງກັນບໍ່ໃຫ້ຄຳສັ່ງຂຽນຖືກຊ້ຳຢ່າງບໍ່ສັງເກດ

## ຕົວຢ່າງການໃຊ້

ນຳເຂົ້າໃນ `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

ຕັ້ງຄ່າລາຍການ peer ຫຼາຍຊ່າງ, ຍຸດ smooth weighted round-robin ແລະ ເວລາ hedge:

```moonbit
// ຊີກພົມ peer string (ໃຊ້ default_port ເມື່ອບໍ່ໄດ້ລະບຸ port ຈະຊັດເຈນ)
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

// ເປີດ retry=true ສຳລັບການອ່ານ ຫຼື ການເຄື່ອນໄຂ idempotent ເທົ່ານັ້ນ, ໃຫ້ອະນຸຍາດປ່ຽນໄປ peer ຕໍ່ໄປເມື່ອເຫຼວ
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## ວິທີການ ແລະ ຄວາມສາມາດ

- ການແຈກຢາຍໂຫຼດ: `Order` ສະໝັກ fast path ທີ່ຍ້າຍການລຳດັບອອກເມື່ອ weight ເທົ່າກັນ ແລະ ບໍ່ມີໂນດ cooldown; `RoundRobin` ສ້າງ smooth weighted round-robin ແລະ constant fast path ສຳລັບໂນດດຽວ, ແຈກຢາຍໂຫຼດ weight ສູງຢ່າງສະເໝີຕາມ priority level; `Random` ເອຮອບຄ່າສະເໝີໂດຍໃຊ້ cumulative non-zero weight
- ການຫຼັງລັບເລຂາຍະໄລ: ສຳລັບ peer ທີ່ເຫຼວຕໍ່ເນື່ອງ, ໃຊ້ cooldown ທີ່ເພີ່ມຕົວຄືນຕະຫຼອດ ໂດຍມີຂີດຈຳກັດດ້ວຍ `max_cooldown_ms`, ດຶງເລີ່ມການນັບ cooldown ໃ໌ເມື່ອການເຊື່ອມໃ໌ສຳເລັດ
- ການແຂ່ງກັນສ້າງການເຊື່ອມຕໍ່ແບບຂ້າມລຽງ: ເມື່ອ `hedge_ms` ເປັນຄ່າບວກ, ຖ້າ dial ຫຼັກເກີນ hedge threshold ແລ້ວຍັງບໍ່ສ້າງການເຊື່ອມຕໍ່ໄດ້, ຈະຍູ້ງ peer ສຽງແຂ່ງກັນສ້າງການເຊື່ອມຕໍ່, ໃຜສຳເລັດກ່ອນຈະຮັບແຮ່ງການເຊື່ອມຕໍ່ ແລະ ຍັກເອົາ branch ທີ່ຊ້າອອກ
- ການເຊື່ອມໃ໌ concurrent ແບບ single-flight: ໃຊ້ [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) ຊ່ວຍ, ເມື່ອ coroutine ຫຼາຍຊ່າງ trigger ການເຊື່ອມໃ໌ພ້ອມກັນ ຈະປະສານຮວມເປັນການສ້າງການເຊື່ອມຕໍ່ຄັ້ງດຽວ

## ການອະທິບາຍ interface

### ການຊີກພົມໂນດ ແລະ ຍຸດການເລືອກ

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: ນິຍາມ ແລະ ຊີກພົມ peer ໂນດແບບກຸ່ມ, ສະໝັກ IPv4, domain ແລະ ແບບ `[IPv6]:port`
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### ການແຂ່ງກັນສ້າງການເຊື່ອມຕໍ່ ແລະ connection manager

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: ການຕັ້ງຄ່າ peer set ແລະ backoff/hedge
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: ສ້າງການເຊື່ອມຕໍ່ແບບຕໍ່ເນື່ອງ ຫຼື concurrent hedge ຕາມລຳດັບການເລືອກຂອງ `PeerSet`
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, ມີ method `message()`

## ການທົດສອບ container ທີ່ local

ສາມາດໃຊ້ການຕັ້ງຄ່າ container ທີ່ຢູ່ໃນ directory ນີ້ເພື່ອຈຳລອງການນອກຂອງໂນດ ແລະ ການປ່ຽນໄປຍຸດຕາມເວລາຈິງ, ເຫັນ [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
