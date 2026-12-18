# demo/db

Biblioteca d'adaptació de detecció de bases de dades i memòries cau per a objectius `native`, `wasm` i `wasm-gc`, destinada a eliminar el codi de connexió duplicat entre els serveis locals de línia d'ordres i els punts d'entrada de funcions perimetral.

Registra les implementacions de connexió i detecció de contraparts de PostgreSQL i Valkey a [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), de manera que el paquet de negoci principal mantingui zero dependències de clients de bases de dades.

## Ús i interfície

Un cop importat al `moon.pkg` del paquet d'entrada amfitrió, n'hi ha prou de registrar-lo una vegada durant la fase d'inici del servei:

```moonbit
// Registra els ganxos de detecció de bases de dades i memòries cau durant la inicialització del servei
@demo_db.register()

// També es poden passar directament cadenes de connexió (admet adreces de múltiples contraparts separades per comes) per executar la detecció
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

La convenció dels valors retornats per la interfície és la següent:

- Si l'entrada és buida o tots els elements són en blanc, retorna `"skipped"`

- Analitza successivament totes les contraparts i crida `@pg.PeerClient::connect` (executa `SELECT version()`) o `@vk.PeerClient::connect` (executa `@vk.ping`); si la primera contrapart no és accessible, passa automàticament a les contraparts següents

- Si la detecció té èxit, retorna `"ok: <text retornat pel servidor>"`; si falla, retorna `"err: <missatge d'error>"`

Altres paràmetres de connexió (com ara TLS, temps d'espera i autenticació) es reutilitzen dels analitzadors d'URI de [pg](https://atomgit.com/anydb/api/tree/main/pg) i [vk](https://atomgit.com/anydb/api/tree/main/vk).
