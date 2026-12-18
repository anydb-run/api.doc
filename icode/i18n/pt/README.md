# anydb/icode

Library de serialização e desserialização binária em colunas para MoonBit, com dupla meta para Native (LLVM) e Wasm-GC, mantendo interoperabilidade byte a byte no protocolo de linha little-endian com a versão Rust `icode` e a versão JS `@i18n.site/icode`.

Campos do mesmo tipo são reorganizados por coluna, combinando compressão por bits, correção de anomalias PFOR, dicionário segmentado de strings e canais SIMD v128 / escalar, equilibrando alto throughput e baixo tamanho de codificação.

## Instalação e configuração

Adicione a dependência de tempo de execução ao projeto e instale a ferramenta de linha de comando de geração de código:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Na pasta do pacote que requer codificação e decodificação, configure o `moon.pkg` (usando o namespace de atributos de ferramentas externas do MoonBit `#icode.*`, zero avisos do compilador, sem necessidade de desativar alertas):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Início rápido

Anote a struct ou enum com `#icode._` (ou anote separadamente com `#icode.encode` / `#icode.decode`):

```moonbit
#icode._
pub enum Kind {
  Sensor
  Gateway
}

#icode._
pub struct Metric {
  id : UInt
  kind : Kind
  label : String
  value : Float
}
```

Execute `icode-gen` para gerar o código de codificação/descodificação `*.icode.mbt` no mesmo diretório (o modo de verificação de CI usa `icode-gen --check`):

```bash
icode-gen
icode-gen --check
```

Serialize ou desserialize diretamente no código de negócios:

```moonbit
// Codificação e decodificação diretas
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Reutilização do buffer de saída para reduzir alocações de memória
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Limite personalizado de comprimento de decodificação (proteção contra entradas malformadas maliciosas)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Composição dos módulos

- `anydb/icode/lib`: runtime binário em colunas de núcleo (`Encode`, `Decode`, `Out`, `IcodeError`, decodificadores de compressão SIMD e escalar)
- `anydb/icode/ast`: biblioteca de análise de sintaxe e geração de código para `#icode.*` baseada em `moonbitlang/parser`
- `anydb/icode/icode-gen`: ferramenta independente de geração de código `icode-gen`, que varre o código-fonte e gera `*.icode.mbt`

## Avaliação de desempenho

Com base em quatro grupos de benchmarks (`log`, `mesh`, `minecraft_savedata`, `mk48`), comparando o oficial `moonbitlang/protobuf` e o `@json` em Native (Apple M2 Max) e Wasm-GC (moonrun release):

- Em comparação com `moonbitlang/protobuf`: o rendimento médio geométrico de serialização em ambos os alvos aumentou 16,5x (Native 31,0x, Wasm-GC 8,8x), a deserialização aumentou 10,8x (Native 8,9x, Wasm-GC 13,0x) e o tamanho original reduziu 57,5%
- Em comparação com `core/json`: o rendimento médio geométrico de serialização em ambos os alvos aumentou 23,6x (Native 33,1x, Wasm-GC 16,8x), a deserialização aumentou 28,8x (Native 26,7x, Wasm-GC 31,1x) e o tamanho original reduziu 87,6%

![Comparação do rendimento de serialização e deserialização do MoonBit (Native e Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Comparativo de tamanho de codificação MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
