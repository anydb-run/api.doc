# http/bench

Basiskomponenten des HTTP-Protokolls, Middleware-Pipelines und Microbenchmark-Suite für HTTP/1.1-Pipelining-Dienste; misst die Verarbeitungsdauer von Request-Header-Parsing, Routing-Dispat­chung und Memory-Pipe-Verbindungsverarbeitung.

Umfasst [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) und [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); für einen Vergleich mit echtem TCP-Loopback siehe [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Ausführung

Microbenchmark-HTTP-Benchmarks auf Memory-Ebene unter Native oder Wasm-GC ausführen:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Native- und Wasm-GC-Microbenchmarks sowie den TCP-Loopback-Vergleichstest mit einem Befehl ausführen:

```bash
bun ./http/bench/script/run.js
```

## Bewertete Tests

- `headers_get_set_64`: Groß-/kleinschreibungsunempfindliche Abfrage, Setzung und Löschung von `Headers`
- `cookie_get_multi_64`: `@base.cookie_get` extrahiert ein angegegebenes Feld aus einem `Cookie`-Request-Header mit mehreren Schlüssel-Wert-Paaren
- `router_mw_put_16`: `PUT`-Routing im `Router` über den Middleware-Stack aus `Cors`, `RealIp` und `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`: Verarbeitung pipelinierter HTTP/1.1-`GET`- und `PUT`-Anfragen über `@h1.serve_conn` in einer Memory-Pipe
