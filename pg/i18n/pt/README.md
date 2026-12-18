# pg

Cliente PostgreSQL assíncrono implementado inteiramente em MoonBit, baseado em pipelines compartilhados e com suporte, na camada de transporte, aos alvos Wasm-GC do Native e do `cloudflare:sockets` do Cloudflare Workers.

Suporte a autenticação SCRAM-SHA-256 / MD5 / texto simples, upgrade para Direct TLS e StartTLS, solicitações de pipeline concorrentes, transações exclusivas com reversão automática via `with_tx`, cache de instruções pré-compiladas com capacidade fixa baseado em `@lru.Lru`, fusão de miss de cache em ida e volta única, canais de notificação assíncrona `LISTEN` / `NOTIFY`, pool de conexões limitado (`Pool`), além de failover entre múltiplos pares e estabelecimento de conexões com hedge (`PeerClient` e `ReadOnly`).

## Exemplo de uso

Importar em `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Conectar-se a um PostgreSQL standalone por meio de uma string de conexão e executar consultas e transações concorrentes:

```moonbit
// Construir a configuração a partir de uma URI e usar with_client para gerenciar automaticamente o fechamento
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Reutilização de pipeline concorrente e acerto de cache de pré-compilação na mesma conexão
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Transação exclusiva: em caso de erro na função ou cancelamento assíncrono, enviar ROLLBACK por meio de protect_from_cancel
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Habilitar roteamento de alta disponibilidade e retentativa de leitura somente para nós PostgreSQL multi-pares:

```moonbit
// Suporte à análise de strings de conexão com múltiplos nós separados por vírgula e estabelecimento de conexões com hedge
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() encapsula a interface Executor; em caso de interrupção da transmissão, realiza failover e retentativas seguras
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Consultas de escrita não são repetidas silenciosamente após a interrupção da conexão
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Projeto de otimização de desempenho

- Fusão de microlotes full-duplex compartilhada no [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` (`auto_pipeline` ativado por padrão, com ajuste ou desativação por meio de `auto_pipeline` e `auto_pipeline_limit`): solicitações concorrentes na mesma conexão são agendadas em microlotes e enviadas; as respostas são reordenadas sequencialmente nas corrotinas de leitura Leader-Follower
- Cancelamento de consultas fora de banda e observabilidade: o `Client` registra o `BackendKeyData` durante a fase de handshake e pode enviar um `CancelRequest` por meio de `cancel_query()` para interromper consultas lentas no servidor; suporta cancelamento agendado com `cancel_on_timeout` e o hook `on_query` para registrar o tempo de execução do SQL
- Importação e exportação em fluxo com `COPY`: por meio de um canal exclusivo, suporta a gravação em lote com `copy_in` e a saída por callbacks quadro a quadro com `copy_out`, isolando transações concorrentes com o pool de conexões limitado `Pool`
- Cache de instruções pré-compiladas com `@lru.Lru`, decodificação de colunas de resultado em formato binário e deduplicação de ida única: instruções SQL com a mesma estrutura são fragmentadas e armazenadas em cache por OID dos parâmetros; na primeira inserção no cache, os `result_formats` são pré-calculados com base em `@pg_proto.supports_binary_result`; em acertos de cache, solicita-se o formato binário para colunas com decodificação binária nativa, mantendo o formato de texto para `type_map` personalizados ou colunas de data e hora; durante a inicialização a frio com a mesma consulta SQL, as solicitações de pré-compilação são fundidas por meio de `@rt.Waiter`; na expulsão do cache, as mensagens `Close(S)` são fundidas em uma única ida e volta para a nova instrução
- Proteção do estado da transação: impede o envio de `BEGIN`, `COMMIT` ou `ROLLBACK` isolados fora de `with_tx`; em caso de exceção dentro de `with_tx` ou cancelamento externo por `@rt.race`, envia `ROLLBACK` na seção não cancelável

## Descrição das interfaces

### Configuração e cliente standalone

- `Config::from_url(url)`: análise de strings de conexão `postgres://` / `postgresql://`, com suporte a `sslmode` (`prefer` / `allow` definem `tls_optional`, com fallback para texto simples quando o servidor rejeita TLS; `require` / `verify-*` exigem TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` e `auto_pipeline`; `Config` também suporta as configurações `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` e `dialer`
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: estrutura de notificação assíncrona, contendo `pid`, `channel` e `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: pool de conexões assíncronas limitado baseado em semáforo, com suporte a `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` e implementa `Executor`
- `Executor`, `Tx`, `QueryResult`, `Row`: uma implementação de `Executor` só precisa fornecer `query` e `simple_query`; `query_one` e `exec` dispõem de implementações padrão baseadas em `query`

### Clientes peer de alta disponibilidade e tipos de erro

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: reutiliza o modelo de configuração de nó único por meio de `node : Config` e, combinado com o conjunto de nós peer e os parâmetros de backoff e hedge, é agendado por [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: implementa `Executor` para roteamento somente leitura e fornece `query_scalar`, permitindo que a lógica de repositório alterne para um nó secundário peer ou para a mesma instância primária
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; fornece os métodos `is_transport()` e `message()`

A codificação e decodificação do protocolo subjacente estão descritas em [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Testes com contêineres locais

O diretório inclui um ambiente de teste PostgreSQL SCRAM-SHA-256 com dois nós; consulte [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Defina `ANYDB_LIVE_DOCKER=1` e execute `moon test --target native pg` para realizar testes de integração ponta a ponta com banco de dados real.
