# ihash

Eine Hochgeschwindigkeitsbibliothek für Hashing, XOF und springbare Schlüsselströme auf Basis von AES-Rundenfunktionen und mehrschichtigen SIMD-Baumfaltungen; das Verhalten entspricht dem Rust-[ihash](https://github.com/u220/ihash)-Protokoll, die Ausgabe ist bitidentisch über alle Backend-Ziele.

Native-Ziele verwenden ARMv8 Crypto AES sowie x86_64 AVX-512 VAES / AES-NI (Laufzeit-Distribution, skalare Fallbacks für Prozessoren ohne Hardware-Befehle). Wasm-Ziele aktivieren SIMD128 VPERM AES; Wasm-GC- und JS-Ziele führen heapfreies T-Table AES aus. Die Bibliothek bietet Zusammenfassungen unterschiedlicher Bitbreiten, inkrementelles Hashing über `Hasher` sowie `Stream`-Schlüsselstrom-Leser mit Unterstützung für `seek` / `fork`.

## Verwendung

In `moon.pkg` einbinden:

```moonbit
import {
  "anydb/api/ihash",
}
```

Zusammenfassungen verschiedener Bitbreiten berechnen, inkrementell schreiben und deterministische Schlüsselströme ableiten:

```moonbit
// 64-Bit- und 256-Bit-Zusammenfassungen in einem Durchgang berechnen
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Inkrementelles Streaming verschiedener Skalaren und Byte-Slices
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Schlüsselstrom erstellen, der zufällige Positionierung (seek) und Verzweigung (fork) ermöglicht
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Schnittstellenbeschreibung

### Zusammenfassungsberechnung

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: Akzeptieren einen Zero-Copy-`BytesView` mit optionaler `seed` und berechnen Zusammenfassungen unterschiedlicher Bitbreite im Little-Endian-Format
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: Zero-Copy-Schnittstellen für Zusammenfassungen auf Basis von `FixedArray[Byte]`

### Inkrementelles Schreiben und Streaming-Schlüsselströme

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Leistungsbewertung

${ ./bench.md }

Der Benchmark-Quellcode und die Plot-Skripte finden sich unter [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
