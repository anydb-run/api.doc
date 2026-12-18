# ihash

Biblioteca de alto desempenho para hashing, XOF e fluxos de chaves com saltos, baseada em funções de rodada AES e redução em árvore SIMD multicamadas, com comportamento compatível com o protocolo Rust [ihash](https://github.com/u220/ihash) e saídas de bits consistentes entre todos os alvos de backend.

Alvos nativos utilizam AES Crypto do ARMv8 e VAES/AES-NI AVX-512 do x86_64 (distribuídos em tempo de execução, com fallback escalar para processadores sem instruções de hardware); alvos Wasm ativam AES VPERM SIMD128; alvos Wasm-GC e JS executam AES T-Table sem alocação de heap, oferecendo resumos de múltiplas larguras, hashing incremental via `Hasher` e leitores de fluxo de chaves `Stream` que suportam `seek` e `fork`.

## Exemplos de uso

Importar em `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Calcular resumos de várias larguras de bits, realizar escritas incrementais e derivar fluxos de chaves determinísticos:

```moonbit
// Calcular de uma só vez resumos de 64 e 256 bits
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Escrever incrementalmente em fluxo diversos escalares e fatias de bytes
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Criar um fluxo de chaves com posicionamento aleatório (seek) e ramificação (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Documentação da interface

### Cálculo de resumos

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: recebem um `BytesView` sem cópia e, opcionalmente, um `seed`, para calcular resumos little-endian de diferentes larguras
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: interfaces de resumo sem cópia para `FixedArray[Byte]`

### Escritas incrementais e fluxos de chaves

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Avaliação de desempenho

${ ./bench.md }

O código-fonte da avaliação e os scripts de plotagem estão em [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
