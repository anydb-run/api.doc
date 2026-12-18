# conn

’n Onderliggende verbindingsenjin wat gedeel word tussen PostgreSQL en Valkey, wat vol-dupleks mikro-bondeleier Leader-Follower-pype, ’n sleutel-gebaseerde eenvlug-verbondkasmemo en ’n begrensde-semafoor-verbindingspoel verskaf.

Vol-dupleks-sokkellees- en -skryfwerk, asynchrone skryfbondeleiering, `@rt.pause()`-batch-afsluiting, Leader-Follower-responsdekodering en -verspreiding, gelyktydige kansellasie en oorslaan, asook eksklusiewe transaksietoegangbeheer word almal in dieselfde pakket gesentreer, sodat hoërvlak-protokolkliënte kan fokus op raamontleding en die semantiese laag. Die onderliggende glyende stroomleeskas `ReadBuf` is in [buf](https://github.com/anydb-run/api/tree/main/buf) geleë.

## Gebruiksvoorbeeld

Voer dit in `moon.pkg` in:

```moonbit
import {
  "anydb/api/conn",
}
```

Konstrueer ’n algemene vol-dupleks-pyp op die transmissielaag en protokol-kodeer-/ontkodeeradapter, en hergebruik verbindings in die verbindingspoel volgens nodusadres:

```moonbit
// Pas versoek- en responsraamstroomprotokole aan met behulp van Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Vol-dupleks gelyktydige uitvoering; interne outomatiese mikro-bondeleiering van aangrensende versoekskrywings
let reply = pipe.execute(wire_bytes, req)

// Kas verbindings volgens adres; gelyktydige eerste verbinding word outomaties eenvlug saamgevoeg
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Ontwerp en werkverrigting

- Mikro-bondeleiering van skrywings: Binne die skryf-uitsluitingspoort word te-stuur-rame eers gekas en word die huidige mikrotaak-skeduleringsblok met `@rt.pause()` afgestaan; boodskappe wat deur gelyktydige koroutines in dieselfde ronde ingedien is, word tot ’n enkele skryfoperasie saamgevoeg, met ’n maksimum wat deur `WRITE_COALESCE_LIMIT` beperk word, wat stelseloproep- en randtyd-interaksietogte verminder
- Leader-Follower-leeskonsentrasie: Op ’n gegewe oomblik slegs een leiende koroutine lees die transmissiestroom en lewer dit een vir een aan die versoek aan die voorkant van die tou oor, of slaan reeds gekanselleerde versoeke oor; voordat dit voltooi of uitstap, word die volgende wagende koroutine gewakker, om mededinging tussen lesers en pypverplasing te voorkom
- Transaksie-eksklusiewe toegangbeheer: `with_exclusive` blokkeer daaropvolgende gewone gelyktydige versoeke totdat die transaksie of batch-operasie afgehandel is, en keer dat ander koroutines se skrywings in die transaksiestroom vermeng

## Interfeesbeskrywing

### Protokoladapter en vol-dupleks-pyp

- `Codec[Req, Resp]` en `StepResult[Resp]`: Koppel gedeeltelike binêre invoer en versoekvoltooi-bepaling los deur `feed`, `step` en `on_fatal`; `StepResult` bevat `NeedMore`, `Done(Resp)`, `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: Skep ’n vol-dupleks-verbindingspyp
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: Dien 'n byte-skyf in of skryf direk na die gedeelde `@buf.ByteBuf` en wag vir die respond
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: Eksklusiewe transaksie-beheerspoort, enkelestap-pompstoot van rame, en wag totdat die skryfry wag
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: Pyplynstatusnavraag en foutkonvergensie

### Verbindingspoel en foutklassifikasie

- `Pool(is_closed~, close_conn~, closed_error~)`: Verbindingspoel met sleutelspesifieke enkelvlug-hergebruik, bied `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()`, `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: Semaforgebaseerde begrensde leen-en-terugbesoringsverbindingspoel, met terugbesorging-gesondheidskontrole en ondersteuning vir `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()`, `close()`
- `classify_error(err)` en `ErrKind`(`Closed`, `Timeout`, `Transport(String)`, `Other`): Klassifiseer onderliggende foute as eenvormige foutkategorieë

Bronkode en toetse word gevind op [conn](https://github.com/anydb-run/api/tree/main/conn).
