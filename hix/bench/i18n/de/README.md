# hix/bench

Mikro-Benchmarks und End-to-End-Scheduling-Performance-Testsuite für das `hix`-RPC-Framework, mit Abdeckung der Line-Protokoll-Kodierung/-Dekodierung, der Cookie-Kodierung und der serverseitigen Verteilung gleichzeitiger Anfragen; Vergleich mit der nativen Rust-`hix`-Referenzimplementierung.

Die Kernkomponenten finden Sie unter [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) und [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Ausführung

Release-Benchmarks unter Native oder Wasm-GC ausführen:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Vollständige Benchmark-Suite für Native, Wasm-GC und die Rust-Kontrollgruppe ausführen und eine Zusammenfassung ausgeben:

```bash
bun ./hix/bench/script/run.js
```

## Bewertete Tests

- `frame_encode_16` / `frame_encode_into_16`: Unabhängige Kodierung von Antwort-Frames in Chargen und Kodierung unter Pufferwiederverwendung
- `frame_decode_16` / `frame_decode_view_16`: Vollständige Dekodierung von Antwort-Frames in Chargen und Zero-Copy-View-Iteration
- `call_li_roundtrip_8`: Roundtrip für `icode`-Kodierung/Dekodierung und Parameterprüfung bei `CallLi`-Batch-Anfragen
- `b64url_roundtrip_64`: Durchsatz der base64url-Kodierung und -Dekodierung von Geräte-Cookies
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: End-to-End-Scheduling für einzelne Unary-Aufrufe, gleichzeitige Batch-Aufrufe und serverseitiges Streaming-Push
- `cookie_i_existing`: Gesamtdauer einer vollständigen RPC-Verbindung mit aktiviertem `CookieI`-Middleware und gültigem Geräte-Cookie
