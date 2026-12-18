# hix/gen

Gerador de código RPC `hix` que gera automaticamente código de distribuição de rotas em MoonBit e stubs de chamada JS/TS para o frontend a partir do código-fonte da API do servidor.

Escaneia as interfaces `pub async fn` e os tipos de dados `#icode._` do MoonBit no diretório especificado, atribuindo e persistindo automaticamente IDs numéricos estáveis para as funções (mantendo marcadores de posição para funções excluídas). Gera também o codificador/decodificador `icode`, o adaptador `RpcHandler` do servidor e as declarações de tipo para o frontend.

Para o tempo de execução do servidor, consulte [hix/core](https://github.com/anydb-run/api/tree/main/hix/core); para a definição do protocolo, consulte [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Como executar

Esta ferramenta só é compilada e executada para o alvo Native. Use parâmetros de linha de comando para especificar o diretório de escaneamento e o caminho de saída:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Descrição dos parâmetros de linha de comando mais comuns:

- `--api <dir>`: Diretório raiz do grupo de APIs a ser escaneado. O padrão é `api`
- `--gen <dir>`: Diretório de saída para o código de distribuição do MoonBit gerado. O padrão é `gen`
- `--js <dir>`: Diretório para o código do cliente JS e `.d.ts` gerado. O padrão é `web/ui`
- `--pkg-prefix <mod/path>`: Prefixo completo do módulo para o pacote do grupo de APIs (obrigatório, por exemplo, `anydb/api/demo/app/api`)
- `--write-pkg`: Força a sobrescrita de `<gen>/moon.pkg` (por padrão, o arquivo só é criado se não existir)
- `-h` / `--help`: Exibe a ajuda sobre o uso da linha de comando

## Convenções de escaneamento e artefatos gerados

### Papéis dos parâmetros reconhecidos

O gerador injeta automaticamente o contexto de tempo de execução ou decodifica os parâmetros da requisição com base no tipo dos parâmetros de `pub async fn`:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: Injeta o contexto da requisição e os manipuladores para escrever cabeçalhos/Cookies na resposta (ao declarar `SetCookie` ou `SetHeader`, a flag `writes_head: true` é marcada automaticamente)
- `@core.StreamTx[T]`: Marca a função como um endpoint de streaming (`is_stream: true`) e encapsula o emissor de streaming
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: Injeta, conforme necessário, extratores assíncronos e gera as respectivas vinculações de autenticação ou código de verificação no frontend
- Demais parâmetros comuns: são tratados como parâmetros de entrada da requisição e geram o decodificador `icode` correspondente

### Descrição dos arquivos gerados

- `<api>/<group>/*.icode.mbt`: Gera codificadores/decodificadores para os tipos marcados com `#icode._` no código-fonte da API
- `<gen>/func.mbt`: Persiste o mapeamento de constantes `FUNC_<GROUP>_<FUNC>` e comentários de marcadores de posição históricos como `// removed: ...`
- `<gen>/<group>.mbt` e `<gen>/<group>.icode.mbt`: Contêm a implementação do `RpcHandler`, o construtor do serviço e o decodificador de múltiplos parâmetros para cada grupo
- `<gen>/mount.mbt` e `<gen>/moon.pkg`: Contêm a função `mount` que registra todas as rotas `PUT /<group>` com um único comando, além da lista de dependências do pacote
- `<js>/<Group>.hix/api.js` e `api.d.ts`: Geram, por grupo, a codificação/decodificação `icode` e as interfaces de chamada para o frontend
