# demo/db

'n Databasis- en kashoeveelhede-detectie-aanpassingsbibliotheek oor `native`, `wasm` en `wasm-gc`-teikens, gebruik om gedupliseerde verbindingskode tussen die kommandoreël se plaaslike diens en die randfunksie-invoerpunte uit te skakel.

Dit registreer die peerverbindings- en detectie-implementerings vir PostgreSQL en Valkey by [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), sodat die kernbesigheidspakket sonder enige databasiskliënt-afhanklikheid bly.

## Gebruik en koppelvlak

Nadat dit in die gasheer-invoerpakket se `moon.pkg` ingevoer is, hoef dit slegs een keer tydens die diens se opstartfase geregistreer te word:

```moonbit
// Registreer die databasis- en kashoeveelhede-detectiehaakpunte tydens diensinitialisering
@demo_db.register()

// Jy kan ook direk 'n verbindingsstring oordra (komma-geskeide adresse van verskeie peernode word ondersteun) om detectie uit te voer
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Die koppelvlak se teruggawe-ooreenkoms is soos volg:

- Wanneer die invoer leeg is of slegs uit leë items bestaan, word `"skipped"` teruggegee

- Ontleed alle peernode opgevolg en roep `@pg.PeerClient::connect` (voer `SELECT version()` uit) of `@vk.PeerClient::connect` (voer `@vk.ping` uit) aan; indien die eerste node onbereikbaar is, word outomaties na die volgende node oorgeskakel

- Wanneer detectie suksesvol is, word `"ok: <teruggaweteks van die bediener>"` teruggegee; indien dit misluk, word `"err: <foutboodskap>"` teruggegee

Verdere verbindingsparameters (soos TLS, tydperk en outentifikasie) word hergebruik uit die URI-ontleders van [pg](https://atomgit.com/anydb/api/tree/main/pg) en [vk](https://atomgit.com/anydb/api/tree/main/vk).
