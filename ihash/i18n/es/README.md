# ihash

Biblioteca de alto rendimiento para hashing, XOF y flujos de clave con salto, basada en la función de ronda de AES y plegado en árbol SIMD multinivel, con comportamiento alineado al protocolo [ihash](https://github.com/u220/ihash) de Rust y salida de bits consistente entre todos los objetivos de backend.

Los objetivos nativos emplean Crypto AES de ARMv8 y VAES / AES-NI de x86_64 AVX-512 (distribución en tiempo de ejecución, con retroceso escalar compatible con procesadores sin instrucciones de hardware); los objetivos Wasm activan SIMD128 VPERM AES; los objetivos Wasm-GC y JS ejecutan AES con T-Table sin asignaciones en heap. Ofrece resúmenes de múltiples anchos, hashing incremental mediante `Hasher` y un lector de flujos de clave `Stream` que admite `seek` / `fork`.

## Ejemplos de uso

Incluir en `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Calcular resúmenes de varios anchos de bits, realizar escrituras incrementales y derivar flujos de clave deterministas:

```moonbit
// Calcular de una vez resúmenes de 64 y 256 bits
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Escribir de forma incremental y en flujo diversos escalares y rebanadas de bytes
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Crear un flujo de clave con posicionamiento aleatorio (seek) y bifurcación (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Documentación de la interfaz

### Cálculo de resúmenes

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: reciben un `BytesView` sin copia y, opcionalmente, un `seed` para calcular resúmenes little-endian de distintas anchuras
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: interfaces de resumen sin copia para `FixedArray[Byte]`

### Escritura incremental y flujos de clave

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Evaluación de rendimiento

${ ./bench.md }

El código fuente de la evaluación y el script de trazado se encuentran en [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
