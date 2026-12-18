# demo/native

Entrada do backend HTTP nativo do aplicativo de exemplo, oferecendo roteamento de interfaces RPC binárias, endpoints de captcha e suporte a parâmetros de operação de processo nativo (não hospeda arquivos estáticos).

Durante a inicialização, o serviço chama [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) para registrar ganchos de detecção, permitindo que execute no ambiente nativo a mesma lógica de detecção de failover do PostgreSQL e do Valkey presente em [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf).

Para integração de frontend (por exemplo, `Captcha.hix`), execute `bun dev` em `~/rs/any/webc` e utilize este serviço de backend, que monitora a porta `18762` por padrão.

## Itens de configuração

Controle o endereço de monitoramento e o destino de conexão do backend por meio de variáveis de ambiente:

- `HOST` e `PORT`: host e porta de monitoramento, padrão `127.0.0.1` e `18762`

- `PG_URL` e `VK_URL`: strings de conexão opcionais para PostgreSQL / Valkey, que suportam múltiplos endereços de nós equivalentes separados por vírgula

- `REUSE_PORT` e `PIN_CPU`: alternador de reutilização de porta e número do núcleo de CPU para vinculação

- `CTRL_UDS` e `READY_FILE`: caminho do socket de controle e arquivo de notificação de prontidão, usados por scripts de teste para aguardar sincronizadamente a inicialização do serviço

## Compilação e testes

```sh
# Compilar e iniciar o backend nativo (monitora http://127.0.0.1:18762 por padrão)
moon run --target native demo/native

# Execute os testes de ponta a ponta que abrangem demo/native e demo/cf
bun test ./demo/test.js
```
