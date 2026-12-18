# icode-gen

Statisches Codegenerierungs-CLI-Tool von `anydb/icode`, das externe Attribute im Format `#icode.*` über die offizielle Syntaxanalyse von `moonbitlang/parser` parst und Code für die Kodierung und Dekodierung ohne Reflexion generiert.

## Installation

```bash
moon install anydb/icode/icode-gen
```

Standardmäßig wird es unter `~/.moon/bin/icode-gen` installiert.

## Verwendung über die Kommandozeile

Führen Sie den Befehl im Stammverzeichnis des Projekts oder in einem angegebenen Verzeichnis aus:

```bash
# Scannen des aktuellen Verzeichnisses und Erzeugen oder Aktualisieren von *.icode.mbt
icode-gen

# Nur das angegebene Paket oder die angegebene Datei scannen
icode-gen src/model.mbt lib/

# Prüfen, ob die erzeugten Dateien auf dem neuesten Stand sind (geeignet für CI; bei veralteten Dateien wird ein von Null abweichender Beendigungscode zurückgegeben)
icode-gen --check
```

## Konfiguration und Annotationen

In dem Paketverzeichnis, das `#icode.*` verwendet, `moon.pkg` konfigurieren (die zweistufige externe Tool-Attribut-Notation erzeugt naturgemäß keinerlei Warnungen, sodass keine Compiler-Warnungen unterdrückt werden müssen):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` liest automatisch den Alias aus der `moon.pkg` des Paketverzeichnisses (Standard ist `@icode`; bei direktem Import von `"anydb/icode/lib"` ohne Alias wird `@lib` verwendet).

Unterstützte Typ- und Feldannotationen:

- `#icode._`: Generiert Encoder und Decoder zugleich
- `#icode.encode` / `#icode.decode`: Generiert ausschließlich die Kodierungs- bzw. Dekodierungslogik (einzeln oder kombiniert verwendbar)
- `#icode.default` (an einer Struktur oder einem nachgestellten Feld): Erlaubt beim Dekodieren älterer Daten, fehlende nachgestellte Felder gemäß `Default::default()` aufzufüllen
- `#icode.default(expr)` (an einem Feld): Fehlende Felder werden mit einem benutzerdefinierten Standardausdruck initialisiert
- `#icode.skip`: Überspringt die Serialisierung und Deserialisierung dieses Feldes

## Regeln für das Verzeichnis-Scannen

`icode-gen` verarbeitet nur gewöhnliche `.mbt`-Quelldateien und überspringt `*.icode.mbt`, `*_test.mbt` und `*_wbtest.mbt`. Beim Scannen werden folgende Build-, Abhängigkeits- und versteckte Verzeichnisse automatisch übersprungen; zudem werden symbolische Links nicht verfolgt, um Fehler durch hängende Links zu vermeiden:

- Alle Verzeichnisse, die mit einem `.` beginnen (z. B. `.git`, `.mooncakes`, `.repos`, `.agents`)
- Die Verzeichnisse `_build`, `target`, `node_modules`, `doc`, `_tmpl` sowie die `*.dSYM`-Verzeichnisse für Debug-Symbole
