# anydb/icode

MoonBit ist eine spaltenbasierte Binär-Serialisierungs- und -Deserialisierungsbibliothek für die Dual-Zielplattformen Native (LLVM) und Wasm-GC, die eine byteweise Interoperabilität über das Little-Endian-Drahtprotokoll mit der Rust-Version von `icode` sowie der JS-Version von `@i18n.site/icode` gewährleistet.

Gleichartige Felder werden spaltenweise neu gruppiert und mit Bitkompression, PFOR-Ausreißer-Bereinigung, segmentierten String-Tabellen sowie v128-SIMD-/Skalar-Kanälen kombiniert, um gleichzeitig hohen Durchsatz und geringes Kodierungsvolumen zu erreichen.

## Installation und Konfiguration

Fügen Sie im Projekt die Laufzeitabhängigkeit hinzu und installieren Sie das Codegenerierungs-CLI-Tool:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Konfigurieren Sie `moon.pkg` im Paketverzeichnis, für das Kodierung und Dekodierung erforderlich ist (unter Verwendung des externen Tool-Attribut-Namensraums `#icode.*` von MoonBit; der Compiler erzeugt keine Warnungen, sodass keine Warnungen deaktiviert werden müssen):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Schnelleinstieg

Markieren Sie eine Struktur oder Aufzählung mit `#icode._` (oder separat mit `#icode.encode` / `#icode.decode`):

```moonbit
#icode._
pub enum Kind {
  Sensor
  Gateway
}

#icode._
pub struct Metric {
  id : UInt
  kind : Kind
  label : String
  value : Float
}
```

Führen Sie `icode-gen` aus, um im selben Verzeichnis die Kodierungs-/Dekodierungscodes in `*.icode.mbt` zu generieren (im CI-Prüfmodus `icode-gen --check` verwenden):

```bash
icode-gen
icode-gen --check
```

Serialisieren oder deserialisieren Sie direkt im Anwendungscodes:

```moonbit
// Direkte Kodierung und Dekodierung
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Ausgabe-Puffer wiederverwenden, um Speicherzuweisungen zu reduzieren
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Benutzerdefinierte Obergrenze für die Dekodierungslänge (Schutz vor bösartig fehlerhaften Eingaben)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Modulstruktur

- `anydb/icode/lib`: Kern-Laufzeitumgebung für die spaltenbasierte Binärserialisierung (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD- und Skalar-Kompressionsdekodierer)
- `anydb/icode/ast`: Bibliothek zur Syntaxanalyse und Codegenerierung mit `#icode.*` auf Basis von `moonbitlang/parser`
- `anydb/icode/icode-gen`: Unabhängiges ausführbares Codegenerierungs-Tool `icode-gen`, das den Quellcode durchsucht und `*.icode.mbt` generiert

## Leistungsbewertung

Basierend auf den vier Benchmark-Sätzen `log`, `mesh`, `minecraft_savedata`, `mk48` – Vergleich der offiziellen `moonbitlang/protobuf` mit `@json` unter Native (Apple M2 Max) und Wasm-GC (moonrun release):

- Im Vergleich zu `moonbitlang/protobuf`: Der geometrische Mittelwert des Serialisierungsdurchsatzes auf beiden Zielplattformen steigt um das 16,5-fache (Native 31,0-fach, Wasm-GC 8,8-fach), die Deserialisierung wird um das 10,8-fache beschleunigt (Native 8,9-fach, Wasm-GC 13,0-fach) und das Rohdatenvolumen wird um 57,5 % reduziert
- Im Vergleich zu `core/json`: Der geometrische Mittelwert des Serialisierungsdurchsatzes auf beiden Zielplattformen steigt um das 23,6-fache (Native 33,1-fach, Wasm-GC 16,8-fach), die Deserialisierung wird um das 28,8-fache beschleunigt (Native 26,7-fach, Wasm-GC 31,1-fach) und das Rohdatenvolumen wird um 87,6 % reduziert

![Vergleich des Durchsatzes von Serialisierung und Deserialisierung in MoonBit (Native und Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Kodierungsvolumenvergleich von MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
