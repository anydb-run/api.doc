# conn

PostgreSQLi ja Valkey vahel jagatav aluskihi ühendusmootor, mis pakub täisdupleksset mikropartiidena liidetud Leader-Follower-piipe, võtmepõhist üksikloomise vahemälu ja piiratud semaforiga ühenduste basseini.

Täisduplekssete soketite lugemine ja kirjutamine, asünkroonne kirjutamiste liitmine, `@rt.pause()`-iga partiiline väljutus, Leader-Follower-vastuste dekodeerimine ja jaotamine, paralleelsete tühistamiste vahelejätmine ning eksklusiivne transaktsioonivärav on koondatud ühte paketti, et ülemise kihi protokollikliendid saaksid keskenduda raamide sõelumisele ja semantilisele kihile. Aluskihi libisev vooglugemise puhver `ReadBuf` asub aadressil [buf](https://github.com/anydb-run/api/tree/main/buf).

## Kasutusnäide

Impordi failis `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Ehita ülekandekihi ja protokolli kodeerimis-/dekodeerimisadapterite põhjal üldotstarbeline täisdupleksne piip ning taaskasuta ühendusi ühenduste basseinis sõlme aadressi järgi:

```moonbit
// Kohanda Codec abil päringute ja vastuste raamivooks protokolle
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Täisdupleksne paralleeltäitmine, sisemiselt liidetakse külgnevad päringukirjutused automaatselt mikropartiideks
let reply = pipe.execute(wire_bytes, req)

// Vahemälu ühendused aadressi järgi, paralleelsed esimesed ühendused ühendatakse automaatselt üksikloomiseks
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Disain ja jõudlus

- Mikropartiidena kirjutamiste liitmine: kirjutamise vastastikuse välistamise luku all puhverdatakse esmalt saatmiseks valmis raamid ning `@rt.pause()`-iga loovutatakse käesolev mikrotöö ajastusviil; samal tsüklil paralleelsetest korutiinidest esitatud sõnumid liidetakse üheks kirjutamiseks. Ülempiir on määratud konstandiga `WRITE_COALESCE_LIMIT`, mis vähendab süsteemikõnede arvu ja vahetusi servaajastusega.
- Leader-Follower-lugemise koondumine: samal hetkel loeb ülekandevoogu ainult üks juhtkorutiin, edastades selle järjest järjekorra esimesele päringule või jättes tühistatud päringud vahele; enne lõpetamist või väljumist äratatakse järgmine ootaja, vältides lugejate paralleelset võistlemist ja piibi nihkumist.
- Transaktsioonide eksklusiivne värav: `with_exclusive` blokeerib järgnevad tavalised paralleelsed päringud, kuni transaktsioon või partiioperatsioon on koondunud, takistades teiste korutiinide kirjutiste segunemist transaktsioonivoogu.

## Liidese kirjeldus

### Protokolliadapterid ja täisduplekssed piibid

- `Codec[Req, Resp]` ja `StepResult[Resp]`: eraldavad `feed`, `step` ja `on_fatal` abil tükeldatud binaarse sisendi päringu lõpetatuse määramisest; `StepResult` sisaldab `NeedMore`, `Done(Resp)`, `Failed(Error)`.
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: loob täisdupleksse ühenduspiibi
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: esitab baidilõigu või kirjutab otse jagatud `@buf.ByteBuf`-i ja ootab vastust
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: eksklusiivne transaktsioonivärav, ühe sammuna tõukeraamide pumpamine ning kirjutamisjärjekorra tühjaks ootamine
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: piibi oleku päring ja tõrgete koondumine

### Ühenduste bassein ja tõrgete klassifitseerimine

- `Pool(is_closed~, close_conn~, closed_error~)`: võtmepõhise üksikloomise taaskasutusega ühenduste bassein, mis pakub `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()`, `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: semaforipõhine piiratud laenutamise ja tagastamise ühenduste bassein, mis toetab tagastamisel tervisekontrolli ning `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()`, `close()`
- `classify_error(err)` ja `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): liigitavad aluskihi tõrked ühtsetesse tõrkekategooriatesse

Lähtekood ja testid asuvad aadressil [conn](https://github.com/anydb-run/api/tree/main/conn).
