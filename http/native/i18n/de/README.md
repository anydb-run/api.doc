# http/native

Hochleistungs-HTTP/1.1-Serverlaufzeitbibliothek für die Native-Plattform, mit integrierten Modulen [http/h1](https://github.com/anydb-run/api/tree/main/http/h1), [http/compress](https://github.com/anydb-run/api/tree/main/http/compress) und [restart](https://github.com/anydb-run/api/tree/main/restart).

Kapselt Port-Listening, Begrenzung der maximalen gleichzeitigen Verbindungen, transparente Zstandard-Komprimierung, `SO_REUSEPORT` und CPU-Core-Pinning, Hot-Handover über die Steuerungs-Unix-Domain-Socket sowie Graceful Drain nach einem Terminierungssignal.

## Verwendungsbeispiel

```moonbit
// Plattformunabhängige Business-Routen erstellen
let app = @srv.Router().get("/ping", (_, sink) => {
  @srv.send_text(sink, @base.STATUS_OK, "pong")
})

// Control-Plane für Neustart ohne Downtime, Obergrenze für Parallelität und Ready-Callback konfigurieren
let cfg : @native.ServerConfig = {
  ..@native.ServerConfig::default(),
  reuse_port: true,
  ctrl_uds: Some("/tmp/app.sock"),
  ready_file: Some("/tmp/app.port"),
  max_connections: 4096,
}

// Native-HTTP-Service starten; nach Listening-Ready den tatsächlichen Port im Callback zurückgeben
@native.Server::serve_addr(
  "127.0.0.1",
  8080,
  app,
  cfg~,
  on_ready=port => println("listening on \{port}"),
)
```

## API-Beschreibung

### Server-Einstiegspunkte

- `Server(service, cfg?, shutdown?, on_ready?)`: Serverinstanz konstruieren; wenn `cfg.compress.enabled` wahr ist, wird `service` automatisch mit `CompressLayer` umhüllt.
- `Server::serve(host, port)`: Bindet an die angegebene Adresse oder übernimmt das Listener-Socket über `ctrl_uds` und verarbeitet Verbindungen fortlaufend, bis ein Exit-Signal empfangen oder die Übergabe an den neuen Prozess abgeschlossen ist.
- `Server::serve_addr(host, port, service, cfg?, shutdown?, on_ready?)`: Einzeiliger Convenience-Wrapper zum Konstruieren und Ausführen des Servers.

### Laufzeitkonfiguration

- `ServerConfig`: Konfigurationsstruktur für den Server, stellt `ServerConfig::default()` bereit.
- `h1` / `compress`: Übergibt jeweils `@h1.H1Config` bzw. `@compress.CompressConfig`.
- `drain_timeout_ms` / `max_connections`: Legt die Timeout-Dauer für den Graceful Drain (Standard: 10000 ms) sowie die Obergrenze für aktive Verbindungen fest.
- `reuse_port` / `pin_cpu`: Aktiviert Port-Wiederverwendung und legt die logische CPU-Nummer fest, an die der aktuelle Thread gebunden wird.
- `ctrl_uds` / `ready_file` / `env`: Konfiguriert den Pfad der Control-Socket für den Hot-Handover, die Ready-Datei für den Listening-Port sowie die Funktion zum Auslesen von Umgebungsvariablen.

Quellcode und Tests siehe [http/native](https://github.com/anydb-run/api/tree/main/http/native).
