# blake3

BLAKE3-Kryptographie-Hash- und Chunked-Merkle-Baumbibliothek, Schnittstellen und Verhalten kompatibel zur Rust-[b3_tree](https://github.com/u220/b3_tree)-Spezifikation.

Unterstützt Einweg-Hashing, Streaming-inkrementelle Abstracts, XOF-beliebige-Länge erweiterte Ausgabe, schlüsselbasierte Nachrichtenauthentifizierung, Kontext-Schlüsselableitung, Chunk-Subhash-Callbacks und Streaming-Chunk-Merge (`Merger`); auf Native-Zielen aktiviert ARMv8 NEON sowie x86_64 AVX-512F+BW / AVX2 Runtime-Distribution C-Erweiterungen, auf Wasm-Zielen SIMD128-Parallelkompression und auf Wasm-GC- sowie JS-Zielen eine Zero-Allocation skalare Register-Implementierung.

## Verwendungbeispiel

In `moon.pkg` einbinden:

```moonbit
import {
  "anydb/api/blake3",
}
```

Berechnung von Standard-Abstracts, Key-Hashes und inkrementellem Chunk-Merge:

```moonbit
// Standard-Einweg-Hash und Slice-Hash
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Schlüssel-Authentifizierung und Kontext-Schlüsselableitung
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Einmalige Ausgabe aller Chunk-Subhashes für Fortsetzungen und Chunk-Verifizierung
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Unabhängige Berechnung des Subhashes eines einzelnen Datenblocks an der Offset-Position, anschließendes geordnetes Merge zur Rekonstruktion des Root-Hashes
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Streaming-inkrementelles Hashing, Chunk-Subhash-Callbacks und Streaming-Root-Merge:

```moonbit
// Standard-Streaming-Einspeisung und erweiterte Ausgabe (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Streaming-Einspeisung mit Subhash-Callback an Chunk-Grenzen
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Verwendung des Streaming-Mergers zum sequenziellen Einspeisen von Subhashes zur Rekonstruktion des Root-Hashes
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Schnittstellendokumentation

### Basis-Abstracts und Key-Modi

- `empty_hash()`: Liefert das Standard-BLAKE3-Abstract für leere Eingabe
- `hash(data)`: Berechnet das Standard-Abstract eines `BytesView`
- `hash_xof(data, out_len)`: Erzeugt ein erweiterbares Output-Abstract mit der angegebenen Byte-Länge
- `keyed_hash(key, data)`: Berechnet BLAKE3-MAC mit dem angegebenen Schlüssel
- `derive_key(context, key_material)`: Leitet einen Schlüssel aus einer domänengetrennten Kontextzeichenkette ab
- `hash_uint64_block(m0, ..., m15, block_len)`: Führt eine Zero-Allocation-Kompression eines in die Nachrichtenregister geladenen Blocks aus und liefert die ersten 64 Bit als Little-Endian-Ganzzahl zurück

### Chunk-Subtrees und paralleles Merge

- `hash_with(data, on_block, block_size?)`: Iteriert über eine Potenzen-2-Chunk-Größe, gibt für jeden Chunk `(offset, block_len, sub_hash)` aus und liefert den Root-Hash zurück
- `hash_blocks(data, block_size?)`: Liefert das Tupel `(root_hash, block_hashes)` zurück
- `part_hash(offset, is_only, data, block_size?)`: Berechnet unabhängig den Subhash eines einzelnen Datenblocks an der `offset`-ausgerichteten Position (`is_only = true`, wenn die Gesamtlänge nicht größer als ein Chunk ist)
- `merge_root(hashes)`: Merged die geordneten Chunk-Subhashes in einem Schritt, um das Root-Abstract wiederherzustellen
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` – Streaming-inkrementelles Merge von Subhashes

### Streaming-inkrementelle Berechnung und Konstanten

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: Konstruiert verschiedene Streaming-Hasher
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: Fügt inkrementell `BytesView`-Daten hinzu, extrahiert Abstracts oder setzt den Zustand zurück
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: Standard-Längekonstanten
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength` – stellt eine `message()`-Methode bereit

## Leistungsbewertung

${ ./bench.md }

Quellcode der Bewertung und Skripte zum Erstellen der Grafiken finden Sie unter [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
