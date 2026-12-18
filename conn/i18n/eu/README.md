# conn

PostgreSQL eta Valkey artean partekatutako beheko mailako konexio-motorra; konexio-duplexeen mikro-loteen bateratzean oinarritutako Leader-Follower kanalizazioak, tekla bakoitzeko bere kabuz konexioa sortzeko cache-poolak eta semaforo mugatuko konexio-poolak eskaintzen ditu.

Konexio-duplexeen soket-irakurketa- eta idazketa-eragiketak, idazketen bateratze asinkronoa, `@rt.pause()` bidezko mailaka bidalketa, Leader-Follower erantzunen deskodetze eta banaketa, konkurrentzia baliogabetzearen salbuespena eta transakzioetarako sarbide-esklusiboa pakete berean biltzen ditu, goiko mailako protokoloaren bezeroek frameen analisian eta semantika-geruzan arreta jartzeko aukera izan dezaten. Beheko mailako irakurketa-bufferraren fluxu arrastakariaren `ReadBuf` [buf](https://github.com/anydb-run/api/tree/main/buf) direktorioan dago.

## Erabilera-adibidea

`moon.pkg` fitxategian inportatu:

```moonbit
import {
  "anydb/api/conn",
}
```

Garraio-geruzan eta protokoloen kodetze-deskodetze-egokigailuetan oinarritutako konexio-duplexeen kanalizazio orokorra eraiki, eta konexioak nodoaren helbidearen arabera berrerabili konexio-polean:

```moonbit
// Codec baten bidez, eskaera- eta erantzun-frameen fluxu-protokoloak egokitu
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Duplexe-konkurrentziaz exekutatu; barrutik, ondoz ondoko eskaerak mikro-loteetan bateratzen dira idazteko
let reply = pipe.execute(wire_bytes, req)

// Konexioak helbidearen arabera cachean gorde; lehen konexio konkurrenteak bere kabuz bateratzen dira automatikoki
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Diseinua eta errendimendua

- Mikro-loteen idazketa-bateratzea: idazketen mutxoa aktibatu ondoren, bidaltzeko frameak cachean gorde eta `@rt.pause()` erabiliz askatu uneko mikro-zereginaren exekuzio-txanda; txanda bereko korutina konkurrenteek bidalitako mezuei elkartu, idazketa bakarrean bidaltzeko. Gehieneko muga `WRITE_COALESCE_LIMIT`-ek ezartzen du, sistema-deien eta errendimenduaren muturreko interakzioen joan-etorria murrizteko
- Leader-Follower irakurketaren konbergentzia: une bakoitzean, korutina gidari bakar batek irakurtzen du garraio-fluxua, eta eskaeren ilararen hasierako eskaerari ematen die, edo baliogabetutako eskaerak saltatzen ditu; amaitu edo irten aurretik, hurrengo itxaronean dagoen korutina esnatzen du, irakurle konkurrenteen lehiak eta kanalizazioaren desbideratzea saihesteko
- Transakzioetarako sarbide-esklusiboa: `with_exclusive`-k blokeatzen ditu ondorengo eskaera konkurrente arruntak, transakzioa edo operazioen mailaka-bateratzea amaitu arte; horrela, bestelako korutinek transakzio-fluxuan idazteak saihesten dira

## Interfazeen deskribapena

### Protokolo-egokigailuak eta konexio-duplexeen kanalizazioak

- `Codec[Req, Resp]` eta `StepResult[Resp]`: `feed`, `step` eta `on_fatal` bidez, banakako binario-sarrerak eta eskaerak amaitu diren zehaztea desakoplatzen dituzte; `StepResult`-ek `NeedMore`, `Done(Resp)` eta `Failed(Error)` barne hartzen ditu
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: konexio-duplexeen kanalizazio bat sortzen du
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: byte-seginbide bat edo zuzenean partekatutako `@buf.ByteBuf` batera bidaltzen du, eta erantzunaren zain geratzen da
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: transakzioetarako sarbide-esklusiboa, frameak urratsez urratz hartzeko eta bidaltzeko eragiketa, eta idazketa-ilara hutsik dagoen zain jartzeko eragiketa
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: kanalizazioaren egoerari buruzko kontsultak eta hutsegiteen konbergentzia

### Konexio-poolak eta hutsegiteen sailkapena

- `Pool(is_closed~, close_conn~, closed_error~)`: tekla bakoitzeko bere kabuz berrerabilitako konexio-pool bat; `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()` eta `length()` eskaintzen ditu
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: semaforoetan oinarritutako maileguan emateko eta itzultzeko konexio-pool mugatu bat; itzulketako osasun-egiaztapena eta `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()` eta `close()` onartzen ditu
- `classify_error(err)` eta `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): beheko mailako hutsegiteak hutsegite-kategoria bateratu batera sailkatzen ditu

Kode-iturria eta probak [conn](https://github.com/anydb-run/api/tree/main/conn) direktorioan daude.
