# blake3

BLAKE3: biblioteca de hashing criptogràfic i verificació de subarbres Merkle per blocs, amb interfície i comportament compatibles amb l'especificació de Rust [b3_tree](https://github.com/u220/b3_tree).

Admet hash d'una sola passada, resums incrementals en flux, sortida d'extensió de longitud arbitrària (XOF), autenticació de missatges amb clau, derivació de claus a partir de context, trucades de retorn per a subhashes de cada bloc i fusió incremental en flux de blocs (`Merger`). En objectius Native, activa extensions en C distribuïdes amb acceleració per ARMv8 NEON i x86_64 AVX-512F+BW / AVX2 en temps d'execució; en objectius Wasm, activa compressió paral·lela amb SIMD128; i en objectius Wasm-GC i JS, executa una implementació escalar sense allocacions basada en registres.

## Exemples d'ús

Importeu-lo a `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Càlcul de resums estàndard, hashes amb clau i fusió incremental per blocs:

```moonbit
// Hash d'una sola passada estàndard i hash de talls
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Autenticació amb clau i derivació de claus a partir de context
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Genera el subhash de cada bloc en una sola passada, per reprendre des d'un punt d'interrupció i verificar blocs
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Calcula de manera independent el subhash d'un únic bloc de dades en un desplaçament determinat i, a continuació, els fusiona en ordre per reconstruir el hash arrel
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Hash incremental en flux, trucades de retorn per subhashes de bloc i fusió en flux de l'arrel:

```moonbit
// Escriptura en flux estàndard i sortida d'extensió (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Escriu en flux i activa trucades de retorn per subhashes en arribar als límits de bloc
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Utilitza un fusionador en flux per inserir els subhashes en ordre i reconstruir el hash arrel
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Documentació de la interfície

### Resums bàsics i modes amb clau

- `empty_hash()`: retorna el resum estàndard de BLAKE3 corresponent a una entrada buida
- `hash(data)`: calcula el resum estàndard d'un `BytesView`
- `hash_xof(data, out_len)`：genera un resum de sortida extensible amb la longitud especificada en bytes
- `keyed_hash(key, data)`: calcula un BLAKE3-MAC mitjançant una clau
- `derive_key(context, key_material)`: deriva una clau a partir d'una cadena de context amb separació de domini
- `hash_uint64_block(m0, ..., m15, block_len)`: executa una compressió sense allocacions en un únic bloc carregat als registres de missatge i retorna els 64 bits inicials com a enter en ordre little-endian

### Subarbres per blocs i fusió paral·lela

- `hash_with(data, on_block, block_size?)`: recorre les dades amb una mida de bloc que sigui potència de dos, genera per a cada bloc `(offset, block_len, sub_hash)` i retorna el hash arrel
- `hash_blocks(data, block_size?)`: retorna una tupla `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: calcula de manera independent el subhash d'un bloc de dades alineat a `offset` (estableix `is_only = true` si la longitud total no supera la d'un bloc)
- `merge_root(hashes)`: fusiona d'una sola vegada els subhashes ordenats de cada bloc per reconstruir el resum arrel
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`, per fusionar subhashes de manera incremental en flux

### Càlcul incremental en flux i constants

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: construeixen diferents tipus d'hashers en flux
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: afegeixen dades incrementals de `BytesView`, extreuen el resum o reinicialitzen l'estat
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: constants de longitud estàndard
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, amb el mètode `message()`

## Avaluació de rendiment

${ ./bench.md }

El codi font de les proves i els scripts de generació de gràfics es troben a [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
