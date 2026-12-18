# demo/db

Biblioteca de adaptação de detecção de banco de dados e cache para alvos `native`, `wasm` e `wasm-gc`, que elimina o código de conexão duplicado entre serviços locais de linha de comando e pontos de entrada de funções de borda.

Registra a implementação de estabelecimento de conexão e detecção de pares para PostgreSQL e Valkey em [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), mantendo o pacote de negócios principal isento de dependências de clientes de banco de dados.

## Uso e interface

Após importar no `moon.pkg` do pacote de entrada do hospedeiro, basta registrar uma vez durante a fase de inicialização do serviço:

```moonbit
// Registre os ganchos de detecção de banco de dados e cache durante a inicialização do serviço
@demo_db.register()

// Também é possível passar diretamente uma string de conexão (suporta múltiplos endereços de pares separados por vírgula) para executar a detecção
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

As convenções dos valores de retorno da interface são as seguintes:

- Se a entrada estiver vazia ou contiver apenas itens em branco, retorna `"skipped"`

- Analisa sequencialmente todos os nós pares e chama `@pg.PeerClient::connect` (executando `SELECT version()`) ou `@vk.PeerClient::connect` (executando `@vk.ping`). Se o primeiro nó for inacessível, alterna automaticamente para os nós subsequentes

- Em caso de detecção bem-sucedida, retorna `"ok: <texto retornado pelo servidor>"`; em caso de falha, retorna `"err: <mensagem de erro>"`

Outros parâmetros de conexão (como TLS, tempo limite e autenticação) são reutilizados dos parsers de URI de [pg](https://atomgit.com/anydb/api/tree/main/pg) e [vk](https://atomgit.com/anydb/api/tree/main/vk).
