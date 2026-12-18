Basierend auf Apple M2 Max (ARM64 / ARMv8 NEON) und AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2) wird der Durchsatz von `@blake3` im Vergleich zum offiziellen Rust `blake3` sowie [b3_tree](https://github.com/u220/b3_tree) bei durchgehender Eingabe, chunkbasierten Teilbäumen (`hash_blocks`) und der Elternknoten-Zusammenführung (`merge_root`) gegenübergestellt:

![Durchsatzvergleich von MoonBit blake3, Rust blake3 und b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Kurznachrichten (`hash_64b` bis `hash_1k`): Der skalare Ein-Block-Registerpfad komprimiert direkt, ohne Scheduling- und SIMD-Ladungsverzögerungen
- Mehrere Blöcke und große Nachrichten (`hash_16k` bis `hash_4m`): Das Native-Ziel verteilt zur Laufzeit je nach Prozessorfähigkeiten die parallelen Mehrblock-Komprimierungskerne für ARMv8 NEON oder x86 AVX2 / AVX-512
- `hash_blocks_4m` und `merge_root`: Bewertung des Durchsatzes bei der Aufteilung von Merkle-Teilbäumen in feste Größen und der inkrementellen Zusammenführung von Root-Hashes; die Ausgabe bleibt bytegenau mit der `b3_tree`-Spezifikation konsistent
- Das Wasm-GC-Ziel verwendet den skalaren Registerpfad und berücksichtigt dabei sowohl die plattformübergreifende Portierbarkeit als auch die Ausgabe-Konsistenz
