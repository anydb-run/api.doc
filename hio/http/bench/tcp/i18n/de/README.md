# http/bench/tcp

HTTP/1.1-Durchsatzvergleich für TCP-Loopback-Server: Unter identischer lokaler Loopback-Konkurrenz wird die Serverleistung des selbst entwickelten [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) mit dem offiziellen `moonbitlang/core/async/http`-Server verglichen.

Mikrobenchmarks auf Speicherebene siehe [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Ausführung

Dieser Benchmark unterstützt nur das Native-Ziel und kann direkt ausgeführt oder über ein Zusammenfassungsskript zur Ausgabe des Durchsatzvergleichs genutzt werden:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Testfälle

- `tcp_get_c1_300`: Kontinuierliche `GET /health`-Anfragen über eine einzelne persistente Verbindung
- `tcp_get_c16_1600`: Gleichzeitige `GET /health`-Anfragen über mehrere persistente Verbindungen
- `tcp_put128_c16_1600`: Gleichzeitige `PUT /echo`-Echo-Anfragen mit 128-Byte-Nutzlast über mehrere persistente Verbindungen
