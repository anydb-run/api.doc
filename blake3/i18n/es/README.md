# blake3

BLAKE3: biblioteca de hash criptográfico y verificación de subárboles de Merkle por bloques, con interfaz y comportamiento compatibles con la especificación de [b3_tree](https://github.com/u220/b3_tree) de Rust.

Admite hash único, resúmenes incrementales en flujo, salida de extensión de longitud arbitraria (XOF), autenticación de mensajes con clave, derivación de claves a partir de contextos, devolución de llamadas para el subhash de cada bloque y fusión de bloques en flujo (`Merger`). En objetivos nativos, habilita extensiones en C distribuidas en tiempo de ejecución con ARMv8 NEON y x86_64 AVX-512F+BW / AVX2; en objetivos Wasm, habilita la compresión paralela con SIMD128; y en objetivos Wasm-GC y JS, ejecuta una implementación escalar sin asignaciones basada en registros.

## Ejemplos de uso

Impórtala en `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Cálculo de resúmenes estándar, hashes con clave y fusiones incrementales por bloques:

```moonbit
// Hash estándar de una sola pasada y hash de segmentos
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Autenticación con clave y derivación de claves a partir de contexto
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Devuelve el subhash de cada bloque en una única pasada, para reanudación desde puntos de interrupción y verificación por bloques
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Calcula de forma independiente el subhash de un único bloque de datos en un desplazamiento dado y, a continuación, lo fusiona en orden para reconstruir el hash raíz
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Hash incremental en flujo, devolución de llamadas para el subhash de cada bloque y fusión de la raíz en flujo:

```moonbit
// Escritura estándar en flujo y salida extensible (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Escribe en flujo y activa la devolución de llamadas del subhash al alcanzar los límites de bloque
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Utiliza un fusionador en flujo para insertar los subhashes en orden y reconstruir el hash raíz
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Descripción de la interfaz

### Resúmenes básicos y modos con clave

- `empty_hash()`: devuelve el resumen estándar de BLAKE3 correspondiente a una entrada vacía
- `hash(data)`: calcula el resumen estándar de `BytesView`
- `hash_xof(data, out_len)`: genera un resumen de salida extensible con la longitud especificada en bytes
- `keyed_hash(key, data)`: calcula un BLAKE3-MAC mediante una clave
- `derive_key(context, key_material)`: deriva una clave a partir de una cadena de contexto con separación de dominio
- `hash_uint64_block(m0, ..., m15, block_len)`: realiza una compresión sin asignaciones sobre un único bloque cargado en los registros de mensaje y devuelve los 64 bits enteros iniciales en orden little-endian

### Subárboles por bloques y fusión paralela

- `hash_with(data, on_block, block_size?)`: recorre los bloques según un tamaño de bloque que sea potencia de 2, devuelve para cada bloque `(offset, block_len, sub_hash)` y retorna el hash raíz
- `hash_blocks(data, block_size?)`: devuelve la tupla `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: calcula de forma independiente el subhash de un único bloque de datos alineado con `offset` (establecer `is_only = true` cuando la longitud total no supere el tamaño de un bloque)
- `merge_root(hashes)`: fusiona de una sola vez los subhashes de los bloques, ordenados, para reconstruir el resumen raíz
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`; realiza fusiones incrementales de subhashes en flujo

### Cálculo incremental en flujo y constantes

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: construye distintos tipos de hashers en flujo
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: añade datos de tipo `BytesView` de forma incremental, extrae el resumen o reinicia el estado
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: constantes de longitud estándar
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`; proporciona el método `message()`

## Evaluación del rendimiento

${ ./bench.md }

El código de evaluación y los scripts de trazado se encuentran en [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
