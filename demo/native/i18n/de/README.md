# demo/native

Der native HTTP-Backend-Einstiegspunkt der Beispielanwendung. Bietet Routing für binäre RPC-Schnittstellen, einen CAPTCHA-Endpunkt sowie Unterstützung für native Prozess- und Betriebsparameter (keine Bereitstellung statischer Dateien).

Beim Start ruft der Dienst [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) auf, um einen Erkennungshook zu registrieren. Dadurch wird im nativen Umfeld dieselbe Failover-Erkennungslogik für PostgreSQL und Valkey ausgeführt wie in [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf).

Für die gemeinsame Frontendentwicklung (z. B. `Captcha.hix`) bitte in `~/rs/any/webc` den Befehl `bun dev` ausführen und zusammen mit diesem Backend-Dienst verwenden, der standardmäßig auf Port `18762` lauscht.

## Konfigurationsoptionen

Lauschadresse und Backend-Verbindungsziel werden über Umgebungsvariablen gesteuert:

- `HOST` und `PORT`: Lausch-Host und -Port, standardmäßig `127.0.0.1` und `18762`

- `PG_URL` und `VK_URL`: Optionale Verbindungszeichenketten für PostgreSQL bzw. Valkey; mehrere gleichwertige Knotenadressen können durch Kommas getrennt werden

- `REUSE_PORT` und `PIN_CPU`: Schalter zur Portwiederverwendung bzw. Nummer des zuzuweisenden CPU-Kerns

- `CTRL_UDS` und `READY_FILE`: Pfad zum Steuerungssocket sowie Datei zur Benachrichtigung über den startbereiten Port, damit Testskripte synchron auf den Dienststart warten können

## Erstellen und Testen

```sh
# Native Backend kompilieren und starten (standardmäßig lauschend auf http://127.0.0.1:18762)
moon run --target native demo/native

# End-to-End-Tests ausführen, die demo/native und demo/cf abdecken
bun test ./demo/test.js
```
