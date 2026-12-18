# captcha/bench

End-to-End-Performance-Benchmark-Suite für Captcha-Generierung per Lichtpartikel-Klick-Selektion, Partikel-Rendering, WebP-Animationskodierung und Klick-Verifikation.

Die Kernbibliothek befindet sich unter [captcha](https://github.com/anydb-run/api/tree/main/captcha), die Vergleichsmetriken finden Sie im Kapitel zur Leistungsbewertung in der Dokumentation der Kernbibliothek.

## Ausführung

Native- und Wasm-GC-End-to-End-Benchmarks ausführen:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

End-to-End-Vergleichsbenchmark zwischen MoonBit und Rust ausführen und Ergebnisse generieren:

```bash
bun ./captcha/bench/script/run.js
```

Hotspot-Funktionen mit Sampling- und Disassemblierungstools analysieren:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Bewertungsgegenstände

- Vollständige Challenge-Generierung: Gesamtdauer für Layoutplanung, Himmellicht-Interpolation, Partikel-Rendering und WebP-Animationskodierung
- Nur Partikel-Rendering: Isolierte Messung der Zeit für das `targets`-Layout und die Partikel- sowie Hintergrundsynthese pro Frame
- Nur Zielableitung: Bewertung der Dauer für die reine Koordinatenableitung mit BLAKE3 und WyRand
- Klick-Verifikation: Bewertung des Speicherverbrauchs und der Dauer der Trefferprüfung im Kreisbereich
