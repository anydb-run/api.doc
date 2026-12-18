# crc

Eine rein in MoonBit implementierte Bibliothek für zyklische Redundanzprüfungen, die gleichzeitig die Ziele Native, Wasm-GC, Wasm und JS unterstützt.

Integriert CRC16-XMODEM, CRC16-CCITT-FALSE sowie durch parallele Tabellensuche optimierte CRC32 und CRC32C und stellt inkrementelle Stream-Rechner sowie eine GF(2)-Matrix-Zusammenführungsschnittstelle bereit.

## Anwendungsbeispiele

In `moon.pkg` einbinden:

```moonbit
import {
  "anydb/api/crc",
}
```

Einmalige Berechnung oder inkrementelle Blockberechnung mit anschließender Zusammenführung der Prüfsummen:

```moonbit
// Einmalige Berechnung von CRC16-XMODEM, CRC32 und CRC32C
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Nach inkrementeller Blockberechnung zurücksetzen und wiederverwenden
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Prüfsummen zweier Datenabschnitte ohne Kenntnis des Originaltextes zusammenführen
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algorithmen und Merkmale

- Alle Schnittstellen akzeptieren `BytesView`; segmentiertes Lesen erfordert keine Kopien
- CRC32 und CRC32C verwenden eine Hauptschleife mit tabellengestützter Segmentverarbeitung, die pro Iteration mehrere Bytes verarbeitet, um den Durchsatz bei großen Datenmengen zu erhöhen
- `crc32_combine` und `crc32c_combine` basieren auf schneller Potenzierung von GF(2)-Matrizen und führen Prüfsummen von Abschnitten in logarithmischer Zeit zusammen

## Schnittstellendokumentation

### Sechzehn-Bit-Prüfsummen

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: Berechnet einmalig die CRC16-XMODEM-Prüfsumme eines Byte-Slices oder eines reinen ASCII-Strings (Initialwert: alle Bits auf null; geeignet für Cluster-Slot-Hashes)
- `crc16_ccitt(data)`: Berechnet einmalig die CRC16-CCITT-FALSE-Prüfsumme
- `Crc16::xmodem()` / `Crc16::ccitt()`: Erzeugt einen inkrementellen Rechner, der mit `update(chunk)`, `finalize()`, `reset()` verwendet wird

### Dreiunddreißig-Bit-Prüfsummen

- `crc32(data)` / `crc32c(data)`: Berechnet einmalig die IEEE-802.3- bzw. Castagnoli-Prüfsumme
- `Crc32::ieee()` / `Crc32::castagnoli()`: Erzeugt einen inkrementellen Rechner, der mit `update(chunk)`, `finalize()`, `reset()` verwendet wird
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: Führt die Prüfsummen zweier benachbarter Abschnitte zur Prüfsumme der verketteten Daten zusammen

Quellcode und Tests finden Sie unter [crc](https://github.com/anydb-run/api/tree/main/crc).
