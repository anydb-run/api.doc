# demo/cf

Ein Backend-Beispiel, das auf [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) basiert und binäre RPC- sowie Captcha-Schnittstellen in Cloudflare Workers Wasm-GC ausführt, und über `cloudflare:sockets` PostgreSQL- und Valkey-Knoten sondiert (keine statischen Dateien).

Dynamische Anfragen gelangen über eine Nicht-JSPI-Callback-Brücke in MoonBit-Koroutinen und realisieren ein dem nativen Einstiegspunkt entsprechendes Routing der Geschäftslogik sowie ein Failover über mehrere Knoten.

Für die Frontend-Integration (z. B. `Captcha.hix`) führen Sie in `~/rs/any/webc` den Befehl `bun dev` aus und verwenden Sie dazu `bun demo/cf/dev.js`, das standardmäßig auf Port `18762` lauscht.

## Architektur und Wiederverwendung

- Zielübergreifende Adapterbibliothek für Sonde [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): Kapselt die Analyse von `PG_URL` und `VK_URL` sowie die Erkennungslogik für mehrere Knoten und wird sowohl von diesem Beispiel als auch von [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) gemeinsam aufgerufen
- Einstiegspunkt-Klebstoff [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): Registriert bei der Modulinitialisierung `@cf_sock.init_cf_sockets()`, `@demo_db.register()` sowie die Routing-Fabrik und exportiert `cf_on` und `http_start` an den Host
- Einstiegspunkt der Socket-Brücke [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): Auf Basis der reinen HTTP-Brücke wird `cloudflare:sockets` angehängt; [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) leitet Anfragen direkt an die Brückenschicht weiter
- Gemeinsame Skripte und Testhilfen: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) ist für die Kodierung und Dekodierung von Binärframes sowie die Analyse von Funktionskennungen zuständig, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) stellt das Laufzeitverzeichnis von `workerd` zusammen, und [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) stellt einen lokalen Simulationsdienst bereit

## Leistungs- und Größenoptimierung

- Inline SIMD128-Befehle: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) aktiviert für die Ziele `wasm` und `wasm-gc` [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) und beschleunigt mithilfe von `@simd`-Vektorbefehlen das Abrufen von Bytes aus Puffern
- Einheitliche Optimierungsprofile: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) und [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) pflegen den von Cloudflare Workers unterstützten Funktionssatz, der durch [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) und [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) standardmäßig aktiviert wird
- Kompromiss zwischen Veröffentlichungs-Bereinigung und Debugging: Release-Builds aktivieren `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` und `--strip-*` zur Entfernung von Debugging-Sektionen; Debug-Builds verwenden `-O1 -g` zur Beibehaltung von Debugging-Symbolen, die Skripte unterstützen eine Überschreibung der Optimierungsebene mit `--opt`
- String-Optimierung während der Linkphase: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) aktiviert `use-js-builtin-string` und `imported-string-constants` und reduziert in Verbindung mit `wasm_esm_integration_builtins` das Volumen der String-Brücken

## Konfigurationshinweise

- Name des Ziel-Workers: `CF_NAME` in der lokalen Datei `demo/cf/conf/cf/CF.js` exportieren oder über die Umgebungsvariable `CF_WORKER_NAME` überschreiben; bei fehlender Konfiguration wird auf [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) zurückgefallen
- Schnittstellen-Anmeldedaten: `CF_TOKEN` und `CF_ID` in `~/.config/token/cf.js` exportieren
- Datenbank- und Cache-Erkennung: `PG_URL` und `VK_URL` in `demo/cf/conf/cf/env.js` oder als Umgebungsvariablen festlegen. Mehrere gleichwertige Knoten werden durch englische Kommas getrennt. [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) erkennt diese als `secret_text` und lädt sie zur Bindung hoch

```sh
# Verbindungszeichenfolge-Beispiel für mehrere Knoten
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Ausführung und Bereitstellung

```sh
# Führt die End-to-End-Tests für demo/native und demo/cf aus (prüft SIMD128, RPC, Captcha und Failover)
bun test ./demo/test.js

# Startet den lokalen workerd-Entwicklungsserver (lauscht standardmäßig auf http://127.0.0.1:18762)
bun demo/cf/dev.js

# Artefakte jeweils mit den Optimierungsebenen Debug und Release kompilieren
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Paketieren, optimieren, zu Cloudflare Workers hochladen und Online-Prüfung ausführen
bun demo/cf/dist.js
```
