# demo/cf

Esempio di backend basato su [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) che esegue interfacce di RPC binarie e di captcha su Cloudflare Workers Wasm-GC e individua i nodi PostgreSQL e Valkey tramite `cloudflare:sockets` (senza hosting di file statici).

Le richieste dinamiche transitano nelle coroutine MoonBit tramite un ponte di callback non-JSPI, realizzando un routing delle operazioni coerente con l'entry point nativo e il failover su più nodi.

Per il debug congiunto del frontend (ad es. `Captcha.hix`), eseguire `bun dev` in `~/rs/any/webc` in abbinamento a `bun demo/cf/dev.js`, che per impostazione predefinita ascolta sulla porta `18762`.

## Architettura e riutilizzo

- Libreria di adattamento per sonde multi-target [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): incapsula l'analisi di `PG_URL` e `VK_URL` e la logica di rilevamento multi-nodo, condivisa tra questo esempio e [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Colla dell'entry point [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): all'inizializzazione del modulo registra `@cf_sock.init_cf_sockets()`, `@demo_db.register()` e la factory di routing, ed esporta verso l'host `cf_on` e `http_start`
- Entry point del ponte socket [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): su base di ponte HTTP puro, monta `cloudflare:sockets`; [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) inoltra direttamente le richieste al livello di ponte
- Script comuni e strumenti di test: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) gestisce la codifica/decodifica dei frame binari e l'analisi degli identificatori di funzione; [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) assembla la directory di esecuzione di `workerd`; [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) fornisce un servizio di simulazione locale

## Ottimizzazione di prestazioni e dimensioni

- Istruzioni SIMD128 inline: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) abilita [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) per i target `wasm` e `wasm-gc`, accelerando la ricerca di byte nei buffer tramite le istruzioni vettoriali `@simd`
- Preimpostazioni di ottimizzazione unificate: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) e [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) mantengono il set di funzionalità supportate da Cloudflare Workers, abilitato di default da [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) e [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js)
- Bilanciamento tra riduzione delle dimensioni in produzione e debug: la build Release attiva `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` e `--strip-*` per rimuovere le sezioni di debug; la build Debug utilizza `-O1 -g` per conservare i simboli di debug; gli script supportano `--opt` per sovrascrivere il livello di ottimizzazione
- Ottimizzazione delle stringhe in fase di linking: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) abilita `use-js-builtin-string` e `imported-string-constants` e, in combinazione con `wasm_esm_integration_builtins`, riduce le dimensioni del bridge per le stringhe

## Note sulla configurazione

- Nome del Worker di destinazione: esportare `CF_NAME` in `demo/cf/conf/cf/CF.js` in locale, oppure sovrascriverlo tramite la variabile d'ambiente `CF_WORKER_NAME`; in assenza di configurazione si ricorre a [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Credenziali dell'interfaccia: esportare `CF_TOKEN` e `CF_ID` in `~/.config/token/cf.js`
- Rilevamento del database e della cache: impostare `PG_URL` e `VK_URL` in `demo/cf/conf/cf/env.js` o tramite variabili d'ambiente; per più nodi peer, separarli con virgole ASCII. [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) li riconoscerà come `secret_text` per il caricamento e l'associazione

```sh
# Esempio di stringa di connessione multi-nodo
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Esecuzione e distribuzione

```sh
# Esegue test end-to-end che coprono demo/native e demo/cf (verifica SIMD128, RPC, captcha e failover)
bun test ./demo/test.js

# Avvia il servizio workerd di sviluppo locale (per impostazione predefinita ascolta su http://127.0.0.1:18762)
bun demo/cf/dev.js

# Compilazione dei prodotti rispettivamente con i livelli di ottimizzazione Debug e Release
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Packaging ottimizzato, upload e distribuzione su Cloudflare Workers con esecuzione delle verifiche online
bun demo/cf/dist.js
```
