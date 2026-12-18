# blake3

Biblioteca de hash criptográfico e verificación de subárbores Merkle por bloques en BLAKE3, coa interface e o comportamento compatibles coa especificación Rust [b3_tree](https://github.com/u220/b3_tree).

Admite hash dunha vez, resumo incremental por fluxo, saída expandida de lonxitude variable XOF, autenticación de mensaxes con chave, derivación de chaves por contexto, callback de subhash por bloque e fusión por fluxo de bloques (`Merger`); activa extensións C con despatch en tempo de execución ARMv8 NEON e x86_64 AVX-512F+BW / AVX2 nos obxectivos Native, compresión paralela SIMD128 nos obxectivos Wasm, e unha implementación escalar sen asignación de memoria nos obxectivos Wasm-GC e JS.

## Exemplos de uso

Engadir en `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Cálculo do resumo estándar, hash con chave e fusión incremental por bloques:

```moonbit
// Hash dunha soa pasada e hash de fatias estándar
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Autenticación con clave e derivación de claves a partir de contextos
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Emite cada subhash de bloque dunha vez, para reanudación desde punto de control e verificación por bloques
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Calcula de xeito independente o subhash dun único bloque de datos nun desprazamento dado, e despois fúndeo en orde para recuperar o hash raíz
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Hash incremental por fluxo, callback de subhash por bloque e fusión por fluxo do hash raíz:

```moonbit
// Escritura en fluxo estándar e saída estendida (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Escritura por fluxo e disparo do callback de subhash nos límites de bloque
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Emprega o fusor por fluxo para introducir os subhash en orde e recuperar o hash raíz
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Descrición da interface

### Modos de resumen básico e con clave

- `empty_hash()`: devolve o resumo BLAKE3 estándar correspondente a entrada baleira
- `hash(data)`: calcula o resumo estándar de `BytesView`
- `hash_xof(data, out_len)`: xera un resumen de saída estendida coa lonxitude especificada en bytes.
- `keyed_hash(key, data)`: calcula o BLAKE3-MAC empregando unha chave
- `derive_key(context, key_material)`: deriva unha chave a partir dunha cadea de contexto con separación de dominios
- `hash_uint64_block(m0, ..., m15, block_len)`: executa compresión sen asignación de memoria sobre un único bloque cargado nos rexistros de mensaxe e devolve os primeiros 64 bits en orde little-endian

### Subárbores por bloques e fusión paralela

- `hash_with(data, on_block, block_size?)`: percorre e emite `(offset, block_len, sub_hash)` por cada bloque cun tamaño en potencias de 2, e devolve o hash raíz
- `hash_blocks(data, block_size?)`: devolve a tupla `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: calcula de xeito independente o subhash dun bloque de datos na posición aliñada a `offset` (estabelecer `is_only = true` cando o tamaño total non supere un único bloque)
- `merge_root(hashes)`: fúnde de xeito inmediato os subhash de bloques ordenados para recuperar o resumo raíz
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`, fusión incremental por fluxo de subhash

### Cálculo incremental en fluxo e constantes

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: constrúen os distintos tipos de hashers por fluxo
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: engade datos de `BytesView` de xeito incremental, extrae o resumo ou reinicia o estado
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: constantes de lonxitude estándar
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, proporciona o método `message()`

## Avaliación do rendemento

${ ./bench.md }

O código de referencia e os scripts de debuxado están dispoñibles en [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
