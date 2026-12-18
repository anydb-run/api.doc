# ihash

Libreria ad alta velocità per hashing, XOF e flussi di chiavi con salti, basata sulle funzioni di round AES e su una struttura a piegatura SIMD multistrato ad albero; il comportamento è conforme al protocollo Rust [ihash](https://github.com/u220/ihash) con output a bit identico su tutti i target backend.

I target nativi utilizzano AES ARMv8 Crypto e AVX-512 VAES / AES-NI per x86_64 (distribuzione a runtime, con fallback scalare per processori privi di istruzioni hardware); i target Wasm abilitano AES VPERM SIMD128, mentre i target Wasm-GC e JS eseguono AES T-Table senza allocazioni su heap. Sono forniti digest di ampiezze multiple, hashing incrementale tramite `Hasher` e un lettore di flussi di chiavi `Stream` che supporta `seek` e `fork`.

## Esempio d'uso

Importare in `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Calcolare digest di diverse ampiezze, eseguire scritture incrementali e derivare flussi di chiavi deterministici:

```moonbit
// Calcolare in un'unica operazione digest a 64 e 256 bit
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Scrittura incrementale a flusso di diversi tipi scalari e slice di byte
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Creare un flusso di chiavi con posizionamento casuale (seek) e biforcazione (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Descrizione delle interfacce

### Calcolo del digest

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: accettano una `BytesView` senza copia e, opzionalmente, un `seed` per calcolare digest little-endian di diverse ampiezze
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: interfacce per digest senza copia su `FixedArray[Byte]`

### Scritture incrementali e flussi di chiavi

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Valutazione delle prestazioni

${ ./bench.md }

Il codice sorgente per le valutazioni e gli script per i grafici sono disponibili in [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
