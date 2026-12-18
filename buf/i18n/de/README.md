# buf

Eine Zero-Copy-Bibliothek für skalierbare Bytepuffer, gleitende Streaming-Lesepuffer sowie das Lesen und Schreiben von Ganzzahlen in Big- und Little-Endian-Darstellung; unterstützt Native, Wasm-GC, Wasm und JS als Zielplattformen.

Verwendet `FixedArray[Byte]` als zusammenhängenden zugrunde liegenden Speicher. Der schreibseitige `ByteBuf` bietet Inline-Schreibzugriffe auf Ganzzahlen und nachträgliches Eintragen von Werten an Ort und Stelle. Der leseseitige `ReadBuf` bietet ein gleitendes Fenster mit amortisiert linearer Laufzeit, Zero-Copy-Zugriff auf Ganzzahlen, ASCII und UTF-8 sowie die Suche nach Zeilenbegrenzern. Bei Inaktivität wird der Puffer verkleinert, um Speicher freizugeben.

## Verwendungbeispiel

Einbindung in `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

`ByteBuf` zum Zusammenstellen binärer Nachrichten und zum Zurückfüllen der Länge verwenden, `ReadBuf` zum Streaming-Parsen von Datenpaketen:

```moonbit
// Erstellt einen Schreibpuffer anhand eines Kapazitätshinweises und schreibt nacheinander Kennung, Längenplatzhalter und Nutzdaten
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Liest Felder und Zeilenbegrenzer inkrementell mit einem gleitenden Lesepuffer
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Schnittstellendokumentation

### Schreibpuffer

- `ByteBuf(capacity?)`: Erstellt einen Schreibpuffer mit optionaler Anfangskapazität
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Fragen die Anzahl der geschriebenen Bytes, die zugrunde liegende Kapazität und das `FixedArray[Byte]` ab
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Wiederverwenden des Puffers, Anpassen der Länge oder Verkleinern bei Inaktivität
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Hängen ein einzelnes Byte, einen Ausschnitt aus einem Array fester Länge, eine `BytesView`, UTF-8-Text und dezimale Ganzzahlen ohne Speicherzuweisungen an
- `utf8_byte_length(text)`: Berechnet ohne Speicherzuweisungen die UTF-8-Länge in Bytes, die der Ausgabe von `write_string_utf8` entspricht
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Hängen Little-Endian-Ganzzahlen an und tragen Werte nachträglich an Ort und Stelle ein
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: Hängen Big-Endian-Ganzzahlen an und tragen Werte nachträglich an Ort und Stelle ein
- `view()` / `to_bytes()`: Geben eine Zero-Copy-`BytesView` des geschriebenen Bereichs zurück oder exportieren unveränderliche `Bytes`

### Gleitender Lesepuffer

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: Erstellt einen Streaming-Lesepuffer mit dauerhaft vorgehaltener Kapazität und einer Obergrenze für die Speicherfreigabe bei Inaktivität
- `push(chunk)` / `consume(n)` / `clear()`: Hängen Datenfragmente an, verschieben das Verbrauchsfenster nach vorn und verkleinern den Puffer nach Überschreiten des Limits auf die dauerhaft vorgehaltene Kapazität, sobald alle Daten verbraucht wurden
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: Fragen das ungelesene Fenster ab und unterstützen indizierte Lesezugriffe, Zero-Copy-Sichtausschnitte und das Extrahieren von Bytes
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: Kopierfreies Lesen von Ganzzahlen in Big- und Little-Endian-Darstellung
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: SWAR-basiertes, allokationsfreies Parsen vorzeichenbehafteter dezimaler ASCII-Ganzzahlen mit Überlaufprüfung
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: Zero-Copy-Prüfung von ASCII, Vergleiche ohne Berücksichtigung der Groß- und Kleinschreibung sowie Stringdekodierung
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: Suchen nach einzelnen Bytes, CRLF und Positionen von Leerzeilentrennern

### Hilfsprogramme für feste Puffer und die Konvertierung zwischen Text und Bytes

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: Lesen Ganzzahlen an einem angegebenen Offset in einer `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: Direktes Little-Endian-Lesen und -Schreiben für `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Bidirektionale Konvertierung zwischen Latin-1-Bytes und JS-Strings mit einem Byte pro Zeichen

## Leistungsbewertung

${ ./bench.md }

Den Benchmark-Quellcode und die Plotting-Skripte finden Sie unter [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
