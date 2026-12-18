# icode/lib

Kernbibliothek für spaltenbasierte binäre Serialisierung und Deserialisierung in MoonBit, ausgerichtet auf die beiden Zielplattformen Native (LLVM) und Wasm-GC.

Gleichartige Felder werden spaltenweise neu gruppiert und komprimiert, was ein geringes Datenvolumen bei hohem Durchsatz gewährleistet und die Little-Endian-Linienprotokoll-Kompatibilität mit der Rust-Version von `icode` beibehält.

## Leistungsbewertung

${ ./bench.md }

## Installations- und Anwendungsbeispiele

Abhängigkeiten und Codegenerierungstools installieren:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

In `moon.pkg` die Laufzeitumgebung importieren (`#icode.*` gehört zum externen Tool-Attribut-Namensraum von MoonBit, ohne Compiler-Warnungen):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Die `#icode._`-Markierung an einer Struktur oder Aufzählung hinzufügen, `icode-gen` ausführen, um den `*.icode.mbt`-Kodier- und Dekodiercode zu generieren, und diesen anschließend direkt aufrufen:

```moonbit
// Direkte Kodierung und Dekodierung
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Wiederverwendung des Ausgabe-Puffers zur Reduzierung von Speicherzuweisungen
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Benutzerdefinierter Grenzwert für die Dekodierungslänge (Schutz vor bösartig verfälschten Eingaben)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Kernschnittstellen

- `encode`: Serialisiert einen Wert, der `Encode` implementiert, in einen deterministischen Little-Endian-Byte-Stream
- `encode_with_out`: Serialisiert unter Wiederverwendung eines `Out`-Puffers
- `decode`: Dekodiert einen Wert, der `Decode` implementiert, unter Verwendung des Standard-Grenzwerts; bei Fehlschlag wird `IcodeError` ausgelöst
- `decode_with_limit`: Dekodiert unter Verwendung eines benutzerdefinierten Spaltenlängen-Grenzwerts
- `Out::new` / `Out::clear`: Erstellt bzw. setzt einen wiederverwendbaren Kodierungspuffer zurück
- `IcodeError`: Aufzählung für Dekodierungsfehler (darunter Grenzwertüberschreitung, ungültige Kodierung, fehlgeschlagene UTF-8-Prüfung, doppelte Schlüssel usw.)
