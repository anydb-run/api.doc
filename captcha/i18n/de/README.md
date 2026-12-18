# captcha

Bibliothek zur Generierung und Überprüfung von Captchas mit dynamischen Lichtpartikeln, die Native, Wasm, Wasm-GC und JS als Zielumgebungen unterstützt.

Das Herausforderungsbild wird als dynamische WebP-Animation gerendert. Intern wird [webp](https://github.com/anydb-run/api/tree/main/webp) für die verlustbehaftete Kodierung der Animation verwendet. Über [blake3](https://github.com/anydb-run/api/tree/main/blake3) erfolgt eine deterministische Schlüsselableitung, während WyRand einen pseudozufälligen Strom bereitstellt, der zustandsfreie Trefferbereiche und eine mit der Rust-Implementierung identische Koordinatenfolge gewährleistet.

## Anwendungsbeispiele

In `moon.pkg` einbinden:

```moonbit
import {
  "anydb/api/captcha",
}
```

Captcha generieren, interaktive Hinweise rendern und Klicks des Benutzers asynchron persistieren und überprüfen:

```moonbit
// Reine Funktion ohne I/O (geeignet, wenn die Host-Umgebung die asynchrone Speicherung selbst verwaltet)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Die Host-Umgebung schreibt asynchron in den Speicher, löscht den Seed bei der Überprüfung atomar und vergleicht anschließend die Klickkoordinaten
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Asynchrone Store-Methode (unterstützt das Anhalten von Koroutinen für den Zugriff auf einen Backend-Speicher)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Herausforderung generieren und asynchron in den Store schreiben (mit Ablaufzeit ttl_s~ Sekunden)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips enthält die geordneten SVG-Hinweisgrafiken, ch.rounds[0].webp den dynamischen WebP-Byte-Stream

// Bei der Überprüfung wird durch atomares del(seed) der Seed verbraucht und anschließend widerrufen
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Mit eigenständigen Funktionen den Trefferbereich ableiten oder eine einzelne Runde generieren:

```moonbit
// Nur die Überprüfungspunkte ableiten, ohne Bildrendering
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Interaktive Grafiken und dynamisches WebP für eine bestimmte Runde separat rendern
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Schnittstellendokumentation

### Vertrag für den asynchronen Speicher

- `Store`: Merkmal zur asynchronen, einmaligen Speicherung des Herausforderungszustands über Koroutinen, bestehend aus `async fn put(Self, Bytes, ttl_s~ : Int32)` (schreibt den Seed samt Ablaufzeit in Sekunden) und `async fn del(Self, Bytes) -> Bool` (löscht atomar und gibt zurück, ob der Seed gültig war)
- `MemStore(max_entries?, now_ms?)`: Referenzimplementierung eines im Speicher gemappten `Store` mit begrenzter maximaler Eintraganzahl und benutzerdefiniertem Clock-Callback

### Einstiegspunkte für Generierung und Überprüfung

- `Config` / `Config::default()`: Konfiguriert Breite und Höhe der Zeichenfläche, Kodierungsqualität, Ablaufzeit, Rundenanzahl sowie Toleranz für Trefferbereiche
- `create_challenge(cfg, salt, seed)`: Reine Funktion ohne I/O, die einen `Challenge` mit allen Runden generiert
- `verify_clicks(cfg, salt, seed, clicks)`: Reine Funktion ohne I/O, die ohne zusätzliche Allokation die Klickkoordinaten und den Trefferstatus der Kreise überprüft
- `Captcha(store, salt, config?)`: Bindet den Deployment-Salt `salt`, eine optionale Konfiguration `Config` und ein Speicher-Backend und überprüft die Parameter
- `Captcha::create_with_seed(seed)`: Generiert asynchron einen `Challenge` und schreibt ihn mit `put(seed, ttl_s~)` in den `store`
- `Captcha::verify(seed, clicks)`: Löst einen atomaren `del(seed)`-Aufruf zum Verbrauch des Seeds aus und überprüft die Klickkoordinaten
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: Gibt nach einem deterministischen Layoutalgorithmus alle `Target` (Mittelpunkte und Trefferradien) zurück und prüft, ob eine Koordinate einen Trefferbereich trifft
- `generate_round(cfg, salt, seed, round_idx)`: Rendert separat das Bild einer einzelnen `Round` sowie die SVG-Hinweise

### Konstanten und Fehler

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: Beschränkungen für Salt-Länge, Seed-Länge, Standard-Ablaufzeit, maximale Anzahl gecachter Seeds sowie maximale Rundenanzahl
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`; stellt die Methode `message()` bereit

## Architekturdesign

- Deterministische kryptografische Ableitung: `hash_uint64_block` von [blake3](https://github.com/anydb-run/api/tree/main/blake3) wird in skalaren Registern ohne Allokation zur Ableitung von Seeds verwendet. Zusammen mit `WyRand` wird eine über Backend-Grenzen hinweg konsistente Trefferkoordinate gewährleistet
- Hintergrundbeleuchtung und Batchverarbeitung von Partikeln: Für die Partikelverteilung werden Sinus- und Kosinus-Phasenkomponenten mithilfe eines Struct-of-Arrays im Voraus berechnet. Das Native-Backend beschleunigt die Hintergrundbeleuchtung sowie die branchenfreie Überblendung von Lichtflecken auf ARM64 NEON und x86_64 AVX2 mithilfe von C/SIMD-Erweiterungen. Die übrigen Backends verwenden skalare oder SWAR-Pfade und schließen unsichtbare Bereiche anhand von Bounding Boxes aus

## Leistungsbewertung

${ ./bench.md }

Die Benchmark-Programme und Konfigurationen zur Analyse der Laufzeiten finden sich unter [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
