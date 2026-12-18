# pg

Tiszta MoonBitben megvalósított aszinkron PostgreSQL-kliens, amely osztott csatornákra és transzportrétegre épül, és támogatja a Native, valamint a Cloudflare Workers `cloudflare:sockets` Wasm-GC célplatformokat.

Támogatja a SCRAM-SHA-256 / MD5 / nyílt szövegű hitelesítést, a közvetlen TLS-t és a StartTLS-frissítést, a párhuzamos csővezetékes kéréseket, a `with_tx` által biztosított kizárólagos, automatikusan visszaállított tranzakciókat, az `@lru.Lru` alapú, rögzített méretű előkomponált utasításgyorsítótárat, a gyorsítótár-miss esetén egyetlen oda-vissza utazásba összevont előkomponálást, az `LISTEN` / `NOTIFY` aszinkron értesítési csatornát, a korlátolt méretű kapcsolati pultot (`Pool`), valamint a több peer közötti hibatűrést és a párhuzamos kapcsolatteremtést (`PeerClient` és `ReadOnly`).

## Használati példa

Importálás a `moon.pkg` fájlba:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Kapcsolódás egy egyedi PostgreSQL-példányhoz kapcsolati karakterlánccal, majd párhuzamos lekérdezések és tranzakciók végrehajtása:

```moonbit
// Konfiguráció létrehozása URI alapján, majd a `with_client` segítségével automatikus életciklus-kezelés és bezárás
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Párhuzamos csővezeték-újrahasználat és előkomponált-utasítás-gyorsítótár-találat ugyanazon a kapcsolaton
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Kizárólagos tranzakció: ha a függvény hibát dob vagy aszinkronos törlés éri, a `protect_from_cancel` segítségével ROLLBACK kerül kiküldésre
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Magas rendelkezésre állású útválasztás és olvasási újrapróbálkozás engedélyezése több PostgreSQL-peer csomópont számára:

```moonbit
// Vesszővel elválasztott többcsomópontú kapcsolati karakterláncok beolvasásának és a párhuzamos kapcsolatteremtésnek a támogatása
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // A `read_only()` beburkolja az Executor interfészt; hálózati megszakadás esetén hibatűrésre vált és biztonságosan újrapróbálkozik
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Írásos lekérdezések hálózati megszakadása esetén nem történik néma újrajátszás
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Teljesítményoptimalizálási tervezés

- Az osztott [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` teljes duplex mikrocsomag-egyesítése (`auto_pipeline` alapértelmezés szerint be van kapcsolva, és a `auto_pipeline` valamint a `auto_pipeline_limit` segítségével állítható vagy kapcsolható ki): az ugyanazon a kapcsolaton futó párhuzamos kérések ütemezői szeletekben, mikrocsomagokba rendezve kerülnek kiküldésre, a válaszok pedig a Leader-Follower olvasókorutinokban a vezeték sorrendje szerint kerülnek vissza a helyükre.
- Sávon kívüli lekérdezéstörlés és megfigyelhetőség: a `Client` a kézfogási szakaszban rögzíti a `BackendKeyData` értéket, a `cancel_query()` segítségével `CancelRequest` küldhető a szerveren futó lassú lekérdezés megszakítására; támogatott a `cancel_on_timeout` időzített törlés, valamint az `on_query` horog az SQL-végrehajtási idő rögzítésére.
- `COPY`-alapú folyamatos importálás és exportálás: kizárólagos csatornán keresztül szinkronizáltan támogatja a `copy_in` tömeges beírását és a `copy_out` keretenkénti callback-kimenetét, miközben a korlátolt méretű kapcsolati pult, a `Pool` elkülöníti a párhuzamos tranzakciókat.
- `@lru.Lru` előkomponált-utasításgyorsítótár, bináris eredményoszlopok dekódolása és egyetlen oda-vissza utazásos deduplikáció: az azonos alakú SQL-eket a paraméterek OID-je alapján részekre osztva tárolja az előkomponált utasításkulcsokat; az első táblalehozatalkor a gyorsítótárba kerülés során a `@pg_proto.supports_binary_result` alapján előre kiszámítja a `result_formats` értéket; gyorsítótár-találat esetén az olyan oszlopok számára, amelyek natív bináris dekódolást támogatnak, bináris eredményformátumot kér, míg az egyéni `type_map`-hez tartozó vagy dátum- és időoszlopoknál megőrzi a szöveges formátumot; párhuzamos hidegindításkor az azonos SQL-ek előkomponálási kéréseit az `@rt.Waiter` egyesíti; a gyorsítótár kiürítésekor a `Close(S)` üzeneteket egyetlen oda-vissza utazásba egyesíti az új utasítással.
- Tranzakciós állapot védelme: megakadályozza a `with_tx`-en kívül önálló `BEGIN`, `COMMIT` vagy `ROLLBACK` kiküldését; ha a `with_tx` belsejében kivétel vagy külső `@rt.race`-törlés történik, a nem törölhető szakaszban `ROLLBACK` kerül kiküldésre.

## Interfészmeghatározás

### Konfiguráció és egyedi kliens

- `Config::from_url(url)`: `postgres://` / `postgresql://` kapcsolati karakterláncok beolvasása; támogatja az `sslmode`-ot (`prefer` / `allow` esetén `tls_optional` állítható be, és ha a szerver elutasítja a TLS-t, nyílt szövegre áll vissza; `require` / `verify-*` esetén TLS kötelező), az `sslrootcert`-et, az `sslnegotiation=direct`-et, az `application_name`-t, a `connect_timeout`-ot és az `auto_pipeline`-t; a `Config` emellett támogatja a `cancel_on_timeout`, az `on_query`, a `query_timeout_ms`, a `stmt_cache_capacity` és a `dialer` konfigurációkat.
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: aszinkron értesítési struktúra, amely a `pid`, a `channel` és a `payload` mezőket tartalmazza.
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: szemaforalapú, korlátolt méretű aszinkron kapcsolati pult, amely támogatja a `with_conn`, a `with_tx`, az `idle_count()`, a `total_count()`, az `is_closed()` és a `close()` műveleteket, továbbá megvalósítja az `Executor` interfészt.
- `Executor`, `Tx`, `QueryResult`, `Row`: az `Executor` implementálásához elegendő a `query` és a `simple_query` megvalósítása; a `query_one` és az `exec` alapértelmezett implementációt kap a `query` alapján

### Magas rendelkezésre állású peer-kliensek és hibatípusok

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: a `node : Config` segítségével újrahasznosítható az egycsomópontos konfigurációs sablon, amelyet a peer-csomópontok gyűjteményével, valamint a backoff- és hedge-paraméterekkel együtt a [peer](https://github.com/anydb-run/api/tree/main/peer) ütemez
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: a csakolvasós útvonalakhoz implementálja az `Executor`-t, és biztosítja a `query_scalar` metódust, amellyel a tárolói logika peer-olvasócsomópontra vagy ugyanarra a főpéldányra válthat
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; biztosítja az `is_transport()` és a `message()` metódust

Az alsóbb rétegű protokoll kódolás- és dekódolásáról lásd: [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Helyi konténeres tesztelés

A könyvtár egy kétcsomópontos PostgreSQL SCRAM-SHA-256 tesztkörnyezetet tartalmaz; lásd: [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Az `ANYDB_LIVE_DOCKER=1` beállításával a `moon test --target native pg` parancs futtatásával végrehajtható élő adatbázison végponttól végpontig tartó integrációs teszt.
