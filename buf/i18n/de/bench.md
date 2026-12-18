Auf Basis von Apple M2 Max (ARM64 / macOS) und AMD Ryzen AI Max+ 395 (x86_64 / Linux) wird unter den Native- und Wasm-GC-Release-Zielen der Leseschreib- und Kapseldurchsatz von `@buf.ByteBuf`, `@buf.ReadBuf` sowie der offiziellen MoonBit-Standardbibliothek `@buffer.Buffer` (`moonbitlang/core/buffer`) verglichen:

![Durchsatzvergleich von MoonBit buf und der Standardbibliothek buffer](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` und `push_u64_le_4k`: Kontinuierliches Schreiben von Little-Endian-Ganzzahlen; Überprüfung der Erweiterungsstrategie eines einzelnen Arrays sowie des Schreibaufwands bei Inline-Byteverpackung
- `push_bytes_64k` und `frame_mux_4k`: Abdeckung des Hinzufügens großer Slice-Blöcke sowie Wiederverwendungspfade für Kopfhängebildung, Platzhalter und In-Place-Rückfüllung mit `patch_uint32_le`
- `push_utf8_4k`: Direktes Massen-Kopieren kodierter Bytes über den ASCII-Schnellpfad, um zeichenweises Scannen und wiederholtes Erweitern zu vermeiden
- `find_byte_4k` und `find_crlf_4k`: `ReadBuf` nutzt SWAR-Byte-Masken innerhalb von Wörtern zur parallelen Erkennung von Trennzeichen und reduziert so zeichenweise Verzweigungsprüfungen
