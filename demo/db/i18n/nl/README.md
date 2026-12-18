# demo/db

Een database- en cache-detectieadaptatiebibliotheek voor de targets `native`, `wasm` en `wasm-gc`, bedoeld om duplicatie van verbindingscode tussen lokale command-line services en edge function-entry points te elimineren.

Het registreert de verbinding- en detectie-implementatie voor PostgreSQL en Valkey in [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), zodat het kernbedrijfspakket geen database-clientafhankelijkheden heeft.

## Gebruik en interface

Na import in het `moon.pkg`-bestand van het host-entry point-pakket moet het slechts eenmalig worden geregistreerd tijdens de opstartfase van de service:

```moonbit
// Registreer database- en cacheldetectiehooks tijdens de serviceinitialisatie
@demo_db.register()

// U kunt ook direct een verbindingsreeks doorgeven (ondersteunt door komma's gescheiden adressen van meerdere peer-nodes) om de detectie uit te voeren
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

De retourwaardeconventies van de interface zijn als volgt:

- Als de invoer leeg is of volledig uit witruimte bestaat, wordt `"skipped"` geretourneerd.

- Alle peer-nodes worden achtereenvolgens geanalyseerd en `@pg.PeerClient::connect` (voert `SELECT version()` uit) of `@vk.PeerClient::connect` (voert `@vk.ping` uit) wordt aangeroepen. Als de eerste node onbereikbaar is, wordt automatisch overgeschakeld naar de volgende node.

- Bij succesvolle detectie wordt `"ok: <serverrespons>"` geretourneerd; bij een mislukking wordt `"err: <foutmelding>"` geretourneerd.

Extra verbindingsparameters (zoals TLS, time-out en authenticatie) worden hergebruikt uit de URI-parsers van [pg](https://atomgit.com/anydb/api/tree/main/pg) en [vk](https://atomgit.com/anydb/api/tree/main/vk).
