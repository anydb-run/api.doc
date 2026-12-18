# demo/db

Eine Anpassungsbibliothek für Datenbank- und Cache-Erkennung über die Ziele `native`, `wasm` und `wasm-gc` hinweg, die redundanten Verbindungscode zwischen lokalen Kommandozeilen-Services und Edge-Function-Entry-Points eliminiert.

Sie registriert die Peer-Verbindungs- und Erkennungsimplementierungen für PostgreSQL und Valkey unter [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), sodass das Kern-Geschäftspaket ohne jegliche Datenbank-Client-Abhängigkeit bleibt.

## Verwendung und Schnittstellen

Nach dem Einbinden in das `moon.pkg` des Host-Entry-Pakets genügt eine einmalige Registrierung während der Serviceinitialisierung:

```moonbit
// Datenbank- und Cache-Erkennungshooks bei der Serviceinitialisierung registrieren
@demo_db.register()

// Alternativ kann ein Verbindungsstring (unterstützt durch Kommas getrennte Adressen mehrerer Peer-Knoten) direkt zur Erkennung übergeben werden
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Die Rückgabewerte der Schnittstelle sind wie folgt definiert:

- Bei leeren Eingaben oder ausschließlich leeren Einträgen wird `"skipped"` zurückgegeben

- Alle Peer-Knoten werden nacheinander aufgelöst und `@pg.PeerClient::connect` (führt `SELECT version()` aus) bzw. `@vk.PeerClient::connect` (führt `@vk.ping` aus) aufgerufen; ist der erste Knoten nicht erreichbar, wird automatisch zum nächsten gewechselt

- Bei erfolgreicher Erkennung wird `"ok: <Serverantworttext>"` zurückgegeben; bei einem Fehler lautet die Rückgabe `"err: <Fehlermeldung>"`

Weitere Verbindungseinstellungen (z. B. TLS, Timeouts und Authentifizierung) werden von den URI-Parsern von [pg](https://atomgit.com/anydb/api/tree/main/pg) und [vk](https://atomgit.com/anydb/api/tree/main/vk) übernommen.
