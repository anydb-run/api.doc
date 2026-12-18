# blake3

Biblioteca de hashing criptográfico e verificação de subárvores de Merkle por blocos BLAKE3, com interface e comportamento compatíveis com a especificação Rust [b3_tree](https://github.com/u220/b3_tree).

Suporta hashing em uma única passagem, resumos incrementais em fluxo, saída estendida de comprimento arbitrário (XOF), autenticação de mensagem com chave, derivação de chave a partir de contexto, callback para subhash de cada bloco e mesclagem de blocos em fluxo (`Merger`). Em alvos Native, habilita extensões em C distribuídas com ARMv8 NEON e x86_64 AVX-512F+BW / AVX2 em tempo de execução; em alvos Wasm, habilita compressão paralela com SIMD128; em alvos Wasm-GC e JS, executa uma implementação escalar sem alocação usando registradores.

## Exemplo de uso

Importe em `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Para calcular resumos padrão, hashes com chave e mesclagem incremental por bloco:

```moonbit
// Hash padrão de uma só vez e hash de fatia
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Autenticação com chave e derivação de chave por contexto
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Retorna o subhash de cada bloco em uma única passagem, para retomada a partir de ponto de interrupção e verificação por bloco
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Calcula de forma independente o subhash de um único bloco de dados em um deslocamento e, em seguida, mescla-os em ordem para restaurar o hash raiz
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Para hashing incremental em fluxo, callback de subhash por bloco e mesclagem de raiz em fluxo:

```moonbit
// Escrita padrão em streaming e saída estendida (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Grava em fluxo e aciona o callback de subhash nos limites dos blocos
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Usa um mesclador em fluxo para inserir os subhashes em ordem e restaurar o hash raiz
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Descrição da interface

### Resumo básico e modos com chave

- `empty_hash()`: retorna o resumo padrão do BLAKE3 para entrada vazia
- `hash(data)`: calcula o resumo padrão de um `BytesView`
- `hash_xof(data, out_len)`: gera resumo de saída extensível com o comprimento de bytes especificado
- `keyed_hash(key, data)`: calcula o BLAKE3-MAC usando uma chave
- `derive_key(context, key_material)`: deriva uma chave a partir de uma string de contexto com separação de domínio
- `hash_uint64_block(m0, ..., m15, block_len)`: realiza compressão sem alocação em um único bloco carregado nos registradores de mensagem e retorna os 64 bits inteiros iniciais em ordem little-endian

### Subárvores de blocos e mesclagem paralela

- `hash_with(data, on_block, block_size?)`: percorre os blocos usando um tamanho de bloco que é potência de 2, retorna `(offset, block_len, sub_hash)` para cada bloco e, ao final, o hash raiz
- `hash_blocks(data, block_size?)`: retorna a tupla `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: calcula de forma independente o subhash de um único bloco de dados alinhado a `offset` (defina `is_only = true` quando o comprimento total não exceder o tamanho de um bloco)
- `merge_root(hashes)`: mescla de uma só vez os subhashes de blocos ordenados para restaurar o resumo raiz
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` — mesclagem incremental de subhashes em fluxo

### Cálculo incremental em streaming e constantes

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: constroem diferentes tipos de hashers em fluxo
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: adicionam dados incrementais do tipo `BytesView`, extraem o resumo ou redefinem o estado
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: constantes de comprimento padrão
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength` — fornece o método `message()`

## Avaliação de desempenho

${ ./bench.md }

O código-fonte de avaliação e os scripts de geração de gráficos estão em [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
