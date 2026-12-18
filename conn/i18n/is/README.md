# conn

Undirbyggt tengivél sem er sameiginleg PostgreSQL og Valkey; veitir tvíhliða örsmáa pakkaþjöppun með Leader-Follower-rási, lykilsértæka einflugupphefð tengingamiðlun og tengingarbú með takmörkuðum merkjum.

Samþætt tvíhliða sokkla- og skrifvinnslu, ósamhliða skriftþjöppun, `@rt.pause()`-hópskrift, Leader-Follower-afkóðun og dreifingu svarenda, samhliða afbótun og sleið á óvirkum beiðnum og einokunarstýring viðskipta í sama pakk, svo yfirborðsprotókólum verði aðeins að einbeita sér að rammagreiningu og merkingarlaginu. Undirbyggt glíðandi streymislesimiðlun `ReadBuf` er í [buf](https://github.com/anydb-run/api/tree/main/buf).

## Notkunaratriði

Innleiðir í `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Byggið almenna tvíhliða rás á flutningalagi og prótókóðunar- og afkóðunarviðmóti og endurnýtið tengingar eftir hnútadressu í tengingarbúinu:

```moonbit
// Aðlagaðu beiðnir og svarara með Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Tvíhliða samhliða framkvæmd; innri örsmá þjöppun sameinar nágrannabeiðnir við skrift sjálfkrafa
let reply = pipe.execute(wire_bytes, req)

// Tengingar miðlunar eftir adressu; fyrsta samhliða tenging sameinast sjálfkrafa í einflugupi
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Hönnun og afkastagetu

- Örsmá skriftþjöppun: Fyrst geyma ramma til afsendingar undir gagnkvæmum útilokunarlási og láta núverandi örverkefnislotu fara með `@rt.pause()`, sameina skilaboð frá samhliða samstarfsþráðum í sömu lotu í eina skrift; hámarkið er takmarkað af `WRITE_COALESCE_LIMIT`, sem dregur úr kerfisfyrirspurnum og samskiptahvörfum við jaðarkeyrslu
- Leader-Follower-lesisameining: Aðeins ein leiðandi samstarfsþráður les flutningsstreymið í einu, afhendir skilaboðunum beiðninni fremst í röð eða sleppir þeim sem hafa verið aflýst, vökvar næsta biðjanda áður en slitið er eða hættið, til að forðast samkeppni lesenda og skekkju í rásinni
- Einokunarstýring viðskipta: `with_exclusive` stöðvar síðari venjulegar samhliða beiðnir þar til viðskipti eða hópaðgerð er lokið, til að koma í veg fyrir að skrift frá öðrum samstarfsþráðum blandist viðskiptastreminu

## Skýringar á viðmótum

### Prótókóðunarviðmót og tvíhliða rásir

- `Codec[Req, Resp]` og `StepResult[Resp]`: Aðskilja brotakennd tvíundarinntak frá ákvörðun um lokunarbeiðni með `feed`, `step` og `on_fatal`; `StepResult` inniheldur `NeedMore`, `Done(Resp)` og `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: Býr til tvíhliða tengingarás
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: Skila byte-sneiði eða skrifa beint í sameiginlegt `@buf.ByteBuf` og bíða eftir svarenda
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: Einokunarstýring viðskipta, ein skrefa innspýting og afsending ramma og bið eftir því að skriftarbiðröð verði tóm
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: Athugun á ástandi rásar og endurheimt eftir bilun

### Tengingarbú og villuflokkun

- `Pool(is_closed~, close_conn~, closed_error~)`: Tengingarbú með lykilsértækri einfluguppi; veitir `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()` og `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: Takmarkað tengingarbú byggð á merkjum, styður heilsufravisskoðun við endurheimt auk `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()` og `close()`
- `classify_error(err)` og `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): Flokkar undirbyggarvillur í sameiginlegar villuflokka

Heimildarkóði og prófanir sjá í [conn](https://github.com/anydb-run/api/tree/main/conn).
