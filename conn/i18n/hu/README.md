# conn

PostgreSQL és Valkey között megosztott, alsóbb szintű csatlakozási motor, amely teljes duplex mikrocsomag-egyesítő Leader-Follower csővezetéket, kulcsalapú önálló csatlakozású gyorsítótár-pultot, valamint korlátos szemaforos csatlakozáspultot biztosít.

A teljes duplex socket-olvasás és -írás, az aszinkron írásegyesítés, a `@rt.pause()`-on alapuló kötegelt kiírás, a Leader-Follower válaszok dekódolása és terjesztése, a párhuzamos lemondások átugrása, valamint a kizárólagos tranzakciós kapu vezérlése egyetlen csomagba tömörítve, így a felső szintű protokollkliens a keretfeldolgozásra és a szemantikai rétegre összpontosíthat. Az alsóbb szintű csúszófolyamú olvasási puffer, a `ReadBuf` a [buf](https://github.com/anydb-run/api/tree/main/buf) könyvtárban található.

## Használati példa

Importálás a `moon.pkg` fájlba:

```moonbit
import {
  "anydb/api/conn",
}
```

Általános teljes duplex csővezeték létrehozása a transzportréteg és a protokoll-kódoló-illesztőprogram alapján, a csatlakozások újrahasznosítása a csatlakozáspultban a csomópont-címek szerint:

```moonbit
// A Codec segítségével illeszkedik a kérések és válaszok keretfolyam-protokolljához
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Teljes duplex, párhuzamos végrehajtás; belül automatikusan mikrocsomagokká egyesíti a szomszédos kérések kiírását
let reply = pipe.execute(wire_bytes, req)

// A cím alapján gyorsítótározza a csatlakozásokat; párhuzamos első csatlakozáskor automatikusan önállóan egyesíti őket
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Tervezés és teljesítmény

- Mikrocsomagos írásegyesítés: az írási kölcsönös kizárás bekapcsolása előtt először gyorsítótárba helyezi a kiírandó kereteket, majd az `@rt.pause()` segítségével átadja a jelenlegi mikrofolyamat ütemezési idődarabját; az ugyanabban a körben párhuzamos korutinok által benyújtott üzeneteket egyetlen kiírássá egyesíti. A felső határt a `WRITE_COALESCE_LIMIT` szabályozza, csökkentve a rendszerhívások számát és a futtatókörnyezettel folytatott oda-vissza interakciókat.
- Leader-Follower olvasási konvergencia: egy adott pillanatban csak egy vezető korutin olvasja a transzportfolyamot, és sorban továbbítja az eredményeket a sor elején álló kérésnek, vagy átugorja a már lemondott kéréseket. Miután befejezte vagy kilépett, felébreszti a következő várakozót, így elkerülhető az olvasók közötti párhuzamos versengés és a csővezeték eltolódása.
- Kizárólagos tranzakciós kapu: a `with_exclusive` blokkolja a további, hagyományos párhuzamos kéréseket mindaddig, amíg a tranzakció vagy a kötegelt művelet le nem zárul, megakadályozva, hogy más korutinok írásai bekeveredjenek a tranzakciós folyamba.

## Felületi ismertető

### Protokollillesztőprogramok és teljes duplex csővezetékek

- `Codec[Req, Resp]` és `StepResult[Resp]`: a `feed`, a `step` és az `on_fatal` segítségével elkülöníti a tömbökre bontott bináris bemenetet a kérés befejeződésének megállapításától; a `StepResult` tartalmazza a `NeedMore`, a `Done(Resp)` és a `Failed(Error)` eseteket.
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: teljes duplex csatlakozási csővezeték létrehozása.
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`：Bajtszeletek beküldése vagy közvetlen beírás a megosztott `@buf.ByteBuf` tárolóba, majd a válasz megvárása
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`：Kizárólagos tranzakciós kapuvezérlés, egylépéses pumpálás és keretküldés, valamint az írási sor várakozása üres állapotra
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`：Pipeline-állapot lekérdezése és hibakonvergencia

### Kapcsolatpool és hibaosztályozás

- `Pool(is_closed~, close_conn~, closed_error~)`：Kulcsalapú, single-flight újrahasznosítású kapcsolatpool, amely az `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()` és `length()` műveleteket biztosítja
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`：Szemaforon alapuló, korlátos kölcsönzési kapcsolatpool, amely támogatja a visszaadás utáni egészség-ellenőrzést, valamint a `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()` és `close()` műveleteket
- `classify_error(err)` és `ErrKind`（`Closed`、`Timeout`、`Transport(String)`、`Other`）：Az alacsony szintű hibák egységes hibakategóriákba való besorolása

Forráskód és tesztek: [conn](https://github.com/anydb-run/api/tree/main/conn).
