# icode-gen

Ferramenta de linha de comando para geração de código estático do `anydb/icode`, que interpreta a sintaxe oficial do `moonbitlang/parser` para analisar atributos externos `#icode.*` e gerar código de codificação e decodificação sem reflexão.

## Instalação

```bash
moon install anydb/icode/icode-gen
```

Instalação padrão em `~/.moon/bin/icode-gen`.

## Uso da linha de comando

Execute no diretório raiz do projeto ou em um diretório especificado:

```bash
# Escaneia o diretório atual e gera ou atualiza os arquivos *.icode.mbt
icode-gen

# Escaneia apenas o pacote ou arquivo especificado
icode-gen src/model.mbt lib/

# Verifica se os arquivos gerados estão atualizados (adequado para CI; retorna código de saída não zero se estiverem desatualizados)
icode-gen --check
```

## Configuração e anotações

Configure o `moon.pkg` no diretório do pacote que utiliza `#icode.*` (atributos de ferramenta externa em dois segmentos são inerentemente livres de avisos, sem necessidade de suprimir qualquer alerta do compilador):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

O `icode-gen` lê automaticamente o `@alias` no `moon.pkg` do diretório do pacote (padrão: `@icode`; se `"anydb/icode/lib"` for importado diretamente sem alias, utiliza-se `@lib`).

Anotações suportadas para tipos e campos:

- `#icode._`: gera o codificador e o decodificador simultaneamente
- `#icode.encode` / `#icode.decode`: gera apenas a lógica de codificação ou apenas a de decodificação (podem ser aplicados individualmente ou em combinação)
- `#icode.default` (aplicado a uma struct ou a um campo final): permite preencher campos finais ausentes com `Default::default()` ao decodificar dados antigos
- `#icode.default(expr)` (aplicado a um campo): o campo ausente é inicializado com uma expressão padrão personalizada
- `#icode.skip`: ignora a serialização e a desserialização deste campo

## Regras de escaneamento de diretórios

O `icode-gen` processa apenas código-fonte `.mbt` comum, ignorando `*.icode.mbt`, `*_test.mbt` e `*_wbtest.mbt`. Durante o escaneamento, pula automaticamente os seguintes diretórios de build, dependências e ocultos, além de não seguir links simbólicos para evitar erros com links órfãos:

- Todos os diretórios que começam com `.` (como `.git`, `.mooncakes`, `.repos`, `.agents`)
- Diretórios `_build`, `target`, `node_modules`, `doc`, `_tmpl` e diretórios de símbolos de depuração `*.dSYM`
