# icode/lib

Biblioteca central de serialização e desserialização binária colunar em MoonBit, voltada para os alvos duplos Native (LLVM) e Wasm-GC.

Campos do mesmo tipo são reorganizados e comprimidos por coluna, equilibrando tamanho reduzido e alto rendimento, mantendo o protocolo de linha em little-endian consistente com a versão em Rust do `icode`.

## Avaliação de desempenho

${ ./bench.md }

## Exemplos de instalação e uso

Instale as dependências e a ferramenta de geração de código:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Importe o runtime em `moon.pkg` (`#icode.*` pertence ao namespace de atributos de ferramentas externas do MoonBit, sem avisos do compilador):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Adicione o marcador `#icode._` em structs ou enums, execute `icode-gen` para gerar o código de codec `*.icode.mbt` e chame diretamente:

```moonbit
// Codificação e decodificação diretas
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Reutilize o buffer de saída para reduzir alocações de memória
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Limite personalizado para o comprimento da decodificação (proteção contra entradas maliciosas e inválidas)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Interfaces principais

- `encode`: serializa um valor que implementa `Encode` em um fluxo de bytes determinístico em little-endian
- `encode_with_out`: serializa reutilizando um buffer `Out`
- `decode`: decodifica um valor que implementa `Decode` usando o limite padrão; em caso de falha, lança `IcodeError`
- `decode_with_limit`: decodifica usando um limite personalizado para o comprimento da coluna
- `Out::new` / `Out::clear`: cria e redefine um buffer de codificação reutilizável
- `IcodeError`: enumeração de erros de decodificação (incluindo acesso fora dos limites, codificação inválida, falha na verificação de UTF-8, chaves duplicadas etc.)
