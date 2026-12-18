# conn

Apatinio lygio ryšio variklis, bendrinamas tarp PostgreSQL ir Valkey, teikiantis dvikrypčius mikropartijų sujungimo Leader-Follower vamzdynus, pagal raktą vienkartinio ryšio kūrimo talpyklą bei riboto dydžio semaforo ryšio baseiną.

Dvikrypčiai lizdų skaitymas ir rašymas, asinchroninis rašymo sujungimas, `@rt.pause()` masinis išvalymas, Leader-Follower atsakymų dekodavimo paskirstymas, lygiagretus atšaukimas ir praleidimas bei išskirtinis transakcijų valdymas sutelkti tame pačiame pakete, kad aukštesnio lygio protokolų klientai galėtų sutelkti dėmesį į kadrų analizę ir semantinį lygį. Apatinio lygio slystantis srauto skaitymo buferis `ReadBuf` yra [buf](https://github.com/anydb-run/api/tree/main/buf).

## Naudojimo pavyzdys

Įtraukti į `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Remiantis transporto sluoksniu ir protokolų kodavimo bei dekodavimo adapteriais sukurti universalų dvikrypį vamzdyną, o ryšio baseine pagal mazgų adresus pakartotinai naudoti ryšius:

```moonbit
// Per Codec adapterį pritaikyti užklausų ir atsakymų kadrų srautų protokolą
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Dvikrypis lygiagretus vykdymas, gretimus užklausų rašymus automatiškai sujungia mikropartijomis
let reply = pipe.execute(wire_bytes, req)

// Ryšius pagal adresą saugo talpykloje, pirmąjį lygiagretų ryšio kūrimą automatiškai sujungia
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Projektavimas ir našumas

- Mikropartijų rašymo sujungimas: įrašant į atskirą muteksą pirmiausia talpykloje saugomi laukiantys kadrai, o per `@rt.pause()` atiduodamas dabartinis mikroužduoties planavimo intervalas; tos pačios ciklo lygiagretosios korutinos pateikti pranešimai sujungiami į vieną rašymą, viršutinė riba nustatoma pagal `WRITE_COALESCE_LIMIT`, taip sumažinant sisteminių kvietimų ir realaus laiko aplinkos sąveikos skaičių
- Leader-Follower skaitymo suvedimas: tuo pačiu metu tik viena lyderio korutina skaito transporto srautą, nuosekliai perduoda jį pirmajai eilėje esančiai užklausiai arba praleidžia atšauktas užklausas, o prieš baigiant arba išeinant pažadina kitą laukiantį dalyvį, taip išvengiant skaitytojų konkurencijos ir vamzdyno nederinimo
- Transakcijų išskirtinis valdymas: `with_exclusive` blokuoja tolesnes įprastas lygiagretas užklausas, kol transakcija ar masinė operacija nebus užbaigta, kad kitų korutinų rašymai nebūtų įterpti į transakcijos srautą

## Sąsajų aprašymas

### Protokolų adapteriai ir dvikrypiai vamzdynai

- `Codec[Req, Resp]` ir `StepResult[Resp]`: per `feed`, `step` ir `on_fatal` atskiria dalimis gaunamą dvejetainę įvestį nuo užklausos užbaigimo nustatymo; `StepResult` apima `NeedMore`, `Done(Resp)`, `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: sukuria dvikrypį ryšio vamzdyną
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: pateikia baitų pjūvį arba tiesiogiai įrašo į bendrinamą `@buf.ByteBuf` ir laukia atsakymo
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: išskirtinis transakcijų valdymas, vienkartinis kadrų siuntimo srauto pumpavimas ir laukimas, kol rašymo eilė taps tuščia
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: vamzdyno būsenos užklausos ir gedimų suvedimas

### Ryšio baseinai ir klaidų klasifikacija

- `Pool(is_closed~, close_conn~, closed_error~)`: pagal raktą vienkartinio ryšio kūrimo talpykla, teikianti `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()`, `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: semaforu grindžiamas riboto dydžio ryšio skolinimo ir grąžinimo baseinas, palaikantis grąžinimo sveikatos patikrą bei `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()`, `close()`
- `classify_error(err)` ir `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): apatinio lygio klaidas suskirsto į vieningas klaidų kategorijas

Šaltinio kodas ir testai pateikti [conn](https://github.com/anydb-run/api/tree/main/conn).
