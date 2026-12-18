# ihash

A bibliotecă de înaltă viteză pentru hash, XOF și fluxuri de chei cu salt, bazată pe funcția de rundă AES și pe o structură arborescentă de pliere SIMD multistrat, cu un comportament compatibil cu protocolul Rust [ihash](https://github.com/u220/ihash), asigurând rezultate identice în biți pentru toate țintele de backend.

Țintele native utilizează AES din setul de instrucțiuni ARMv8 Crypto și VAES / AES-NI din setul x86_64 AVX-512 (distribuire la runtime, cu revenire la implementări scalare pentru procesoarele fără instrucțiuni hardware); ținta Wasm activează AES VPERM SIMD128, iar țintele Wasm-GC și JS rulează AES cu T-Table fără alocări pe heap. Oferă rezumate de lățimi multiple, hashing incremental prin `Hasher` și un cititor de fluxuri de chei `Stream` care suportă `seek` / `fork`.

## Exemplu de utilizare

Importați în `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Calculați rezumate de diverse lățimi, efectuați scrieri incrementale și derivați fluxuri de chei deterministe:

```moonbit
// Calculează o singură dată rezumate de 64 și 256 de biți
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Scriere incrementală în flux a diverselor valori scalare și felii de biți
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Creează un flux de chei care permite localizarea aleatorie (seek) și ramificarea (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Descrierea interfețelor

### Calculul rezumatelor

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: primesc un `BytesView` fără copiere și, opțional, un `seed`, calculând rezumate little-endian de diverse lățimi
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: interfețe de rezumat fără copiere pentru `FixedArray[Byte]`

### Scriere incrementală și fluxuri de chei

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Evaluarea performanței

${ ./bench.md }

Codul sursă pentru evaluare și scripturile de generare a graficelor se găsesc în [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
