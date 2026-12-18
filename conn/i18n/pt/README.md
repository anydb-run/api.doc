# conn

Motor de conexão subjacente compartilhado entre PostgreSQL e Valkey, que fornece pipelines Leader-Follower full-duplex com microagregação, pool de cache de conexões com primeiro acesso independente por chave e pool de conexões limitado por semáforo.

Agrupa em um único pacote a leitura e escrita full-duplex de sockets, a agregação assíncrona de escritas, o descarregamento em lote com `@rt.pause()`, a decodificação e distribuição de respostas Leader-Follower, o pulo de cancelamentos concorrentes e o controle exclusivo de transações, permitindo que o cliente do protocolo de camada superior se concentre na análise de frames e na camada semântica. O buffer de leitura deslizante de fluxo subjacente `ReadBuf` está localizado em [buf](https://github.com/anydb-run/api/tree/main/buf).

## Exemplo de uso

Importar em `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Construir um pipeline full-duplex genérico com base no adaptador de camada de transporte e codificação/decodificação de protocolo, reutilizando conexões no pool por endereço de nó:

```moonbit
// Adaptar o protocolo de fluxo de frames de requisição e resposta por meio do Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Execução concorrente full-duplex, com agregação automática de microtarefas de escritas de requisições adjacentes
let reply = pipe.execute(wire_bytes, req)

// Cache de conexões por endereço, com fusão automática do primeiro acesso concorrente
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Projeto e desempenho

- Agregação de microtarefas de escrita: sob o mutex de escrita, os frames a serem enviados são primeiro armazenados em cache e `@rt.pause()` cede o fragmento de agendamento da microtarefa atual, combinando as mensagens enviadas por corrotinas concorrentes na mesma rodada em uma única escrita. O limite é controlado por `WRITE_COALESCE_LIMIT`, reduzindo chamadas de sistema e interações de ida e volta no tempo de execução de borda
- Convergência de leitura Leader-Follower: em um dado momento, apenas uma corrotina líder lê o fluxo de transporte, entregando sequencialmente à requisição no início da fila ou pulando requisições já canceladas. Antes de concluir ou sair, desperta o próximo aguardante, evitando disputas entre leitores e dessincronização do pipeline
- Controle exclusivo de transações: `with_exclusive` bloqueia requisições concorrentes comuns subsequentes até que a transação ou operação em lote seja concluída, impedindo que escritas de outras corrotinas se misturem ao fluxo da transação

## Descrição das interfaces

### Adaptador de protocolo e pipeline full-duplex

- `Codec[Req, Resp]` e `StepResult[Resp]`: desacoplam a entrada binária fragmentada da determinação de conclusão da requisição por meio de `feed`, `step` e `on_fatal`; `StepResult` inclui `NeedMore`, `Done(Resp)` e `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: cria um pipeline de conexão full-duplex
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: envia um slice de bytes ou escreve diretamente no `@buf.ByteBuf` compartilhado e aguarda a resposta
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: controle exclusivo de transações, extração e envio de frames em um único passo e aguarda que a fila de escrita fique ociosa
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: consulta de estado do pipeline e recuperação de falhas

### Pool de conexões e classificação de erros

- `Pool(is_closed~, close_conn~, closed_error~)`: pool de conexões com reutilização independente por chave, fornecendo `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()` e `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: pool de conexões com empréstimo limitado baseado em semáforo, com verificação de integridade na devolução e `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()` e `close()`
- `classify_error(err)` e `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): classificam erros de baixo nível em categorias de erro unificadas

O código-fonte e os testes estão em [conn](https://github.com/anydb-run/api/tree/main/conn).
