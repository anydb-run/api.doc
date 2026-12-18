# ihash

Biblioteca de alto rendemento para hashes, XOF e fluxos de claves saltables, baseada en funcións de rolda AES e redución en árbore SIMD multinivel, cun comportamento compatible co protocolo Rust [ihash](https://github.com/u220/ihash) e bits de saída idénticos en todos os obxectivos de backend.

Os obxectivos nativos empregan AES de ARMv8 Crypto e VAES / AES-NI AVX-512 de x86_64 (distribución en tempo de execución; retrocompatibilidade con procesadores sen instrucións de hardware mediante versións escalares). Os obxectivos Wasm activan AES SIMD128 VPERM, mentres que Wasm-GC e JS executan AES T-Table sen asignacións no montón. Ofrece resumos de varias anchuras, hash incremental mediante `Hasher` e lectores de fluxos de claves `Stream` compatibles con `seek` e `fork`.

## Exemplos de uso

Engádase en `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Calcular resumos de varias anchuras, realizar escrituras incrementais e derivar fluxos de claves deterministas:

```moonbit
// Calcular dunha soa vez resumos de 64 e 256 bits
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Escribir de forma incremental e en fluxo distintos escalares e cortes de bytes
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Crear un fluxo de claves que permita localización aleatoria (seek) e ramificación (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Descrición das interfaces

### Cálculo de resumos

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: reciben un `BytesView` sen copia e, opcionalmente, un `seed`, e calculan resumos de distintas anchuras en little-endian
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: interfaces de resumo sen copia para `FixedArray[Byte]`

### Escritura incremental e fluxos de claves

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Avaliación do rendemento

${ ./bench.md }

O código fonte da avaliación e o script de trazado están en [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
