# peer

Biblioteca genérica de gerenciamento de conexões de alta disponibilidade para múltiplos pares, oferecendo seleção de políticas de balanceamento de carga, backoff exponencial com resfriamento e disjuntores, fusão de reconexão single-flight, estabelecimento de conexões com hedge intercalado e failover idempotente e seguro.

Adequada para cenários com múltiplos nós pares PostgreSQL, Valkey ou quaisquer nós de servidor sem estado, desacoplando o gerenciamento de conexões das políticas de segurança de leitura e escrita: a reconexão e a repetição são executadas apenas quando o chamador indica explicitamente que a operação é idempotente (`retry=true`) e a falha se deve a uma desconexão na camada de transporte, evitando a repetição silenciosa de comandos de escrita.

## Exemplo de uso

Importar em `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

Configurar a lista de múltiplos pares, a política de rodízio ponderado suave e o atraso de hedge intercalado:

```moonbit
// Analisa strings de pares (usa default_port quando a porta não é especificada explicitamente)
let p1 = @peer.Peer::parse("10.0.0.1:6379", default_port=6379, weight=2)
let p2 = @peer.Peer::parse("10.0.0.2", default_port=6379, weight=1)

let conf = @peer.PeerConfig(
  [p1, p2],
  balance=@peer.Balance::RoundRobin,
  hedge_ms=50,
)
let mgr = @peer.PeerManager::connect(
  conf,
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  peer => open_backend(peer),
)
defer mgr.close()

// Ative retry=true apenas para operações de leitura ou idempotentes, permitindo a alternância para o próximo par e a repetição após uma desconexão
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritmos e desempenho

- Balanceamento de carga: `Order` suporta um caminho rápido que pula a ordenação quando os pesos são iguais e não há nós em resfriamento; `RoundRobin` implementa rodízio ponderado suave e um caminho rápido constante para nós individuais, distribuindo uniformemente o tráfego de alto peso de acordo com os níveis de prioridade; `Random` realiza amostragem com base na acumulação de pesos não nulos
- Backoff exponencial com resfriamento: evita pares com falhas consecutivas aplicando um tempo de resfriamento que dobra progressivamente, limitado por `max_cooldown_ms`; a contagem de resfriamento é reiniciada após uma reconexão bem-sucedida
- Estabelecimento de conexões com hedge intercalado: quando `hedge_ms` é positivo, se a discagem principal ultrapassar o limite de hedge sem estabelecer a conexão, os nós de reserva são ativados antecipadamente para competir pelo estabelecimento; o primeiro a ter sucesso assume a conexão e cancela o ramo lento
- Reconexão single-flight concorrente: reutiliza [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) para consolidar automaticamente em uma única reconexão quando múltiplas corrotinas acionam a reconexão por desconexão simultaneamente

## Documentação da API

### Análise e seleção de nós

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: definem e analisam em lote nós pares, suportando formatos IPv4, nomes de domínio e `[IPv6]:port`
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Estabelecimento de conexões com hedge e gerenciador de conexões

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: conjunto de pares e configurações de backoff e hedge
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: inicia a discagem sequencial ou concorrente com hedge de acordo com o `PeerSet`
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, com método `message()`

## Testes com contêineres locais

É possível usar as configurações de contêiner no diretório para simular falhas de nós e alternâncias em tempo real; veja [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
