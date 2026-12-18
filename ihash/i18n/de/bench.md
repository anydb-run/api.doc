Basierend auf Apple M2 Max (ARM64 / ARMv8 Crypto) und AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI) wird der Durchsatz von `@ihash` im Vergleich zu Rust [ihash](https://github.com/u220/ihash) und der Standardbibliothek `@builtin.Hasher` von MoonBit bei Nachrichten unterschiedlicher Größe und CTR-Schlüsselstromauffüllung gegenübergestellt:

![Durchsatzvergleich: MoonBit ihash, Rust ihash und Standardbibliothek](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Kurznachrichtenbereich (`hash_16b` bis `hash_256b`): Schwerpunkt auf dem festen Overhead durch Aufrufkonvention, Stack-Frame-Vorbereitung und die AES-Faltung einer einzelnen Runde
- Mittel- bis großvolumiger Nachrichtsbereich (`hash_1k` bis `hash_1m`): Das Native-Ziel faltet Eingabeblöcke parallel über mehrkanalige Hardware-Befehlspipelines und schöpft damit die Grenzen von Speicherzugriff und Decode-Bandbreite aus
- `stream_1m`: Bewertung des Ausgabedurchsatzes von `Stream::fill` bei der masenhaften Erzeugung des AES-CTR-Schlüsselstroms über Hardware-Befehle
- Das Wasm-GC-Ziel führt eine heapbelegfreie T-Table-AES-Implementierung aus und gewährleistet bitidentische Übereinstimmung mit den Referenzimplementierungen für Native und Rust
