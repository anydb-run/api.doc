# peer

Biblioteca xeral de xestión de conexións de alta dispoñibilidade para escenarios multipar, que ofrece selección de estratexias de equilibrio de carga, reexposición exponencial con fusible, fusión de reconexións individuais, establecemento de conexións mediante contrapeso entrelazado e cambio de fallos idempotente e seguro.

Adecuada para escenarios con varios nodos par de PostgreSQL, Valkey ou calquera servidor sen estado, desacopla a xestión de conexións das estratexias de seguridade de lectura e escritura: só executa reconexión e reintento cando o chamador indica explicitamente que a operación é idempotente (`retry=true`) e a causa do fallo é unha desconexión a nivel de transporte, evitando a repetición silenciosa de instrucións de escritura.

## Exemplo de uso

Importar en `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

Configurar a lista de nodos par, a estratexia de reparto ponderado suave e o atraso de contrapeso entrelazado:

```moonbit
// Analizar as cadeas de nodos par (se non se especifica explicitamente un porto, úsase default_port)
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

// Activar retry=true só para operacións de soa lectura ou idempotentes, permitindo cambiar ao seguinte nodo par e reintentalo tras unha desconexión
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritmos e rendemento

- Equilibrio de carga: `Order` permite unha vía rápida que omite a ordenación cando todos os nodos teñen o mesmo peso e ningún está en período de reexposición; `RoundRobin` implementa un reparto ponderado suave e unha vía rápida constante por nodo, distribuíndo uniformemente o tráfico de maior peso segundo a prioridade; `Random` realiza mostraxes baseadas na acumulación de pesos distintos de cero
- Reexposición exponencial: evita os nodos par que fallan continuamente aplicando tempos de reexposición que se duplican progresivamente, cun límite imposto por `max_cooldown_ms`; tras unha reconexión satisfactoria, reiníciase o contador de reexposición
- Establecemento de conexións mediante contrapeso entrelazado: cando `hedge_ms` é positivo, se a chamada principal non logrou establecer a conexión tras superar o limiar de contrapeso, actívase con antelación un nodo de reserva para competir; o primeiro en ter éxito asume a conexión e cancela a rama máis lenta
- Reconexións individuais concurrentes: reutiliza [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) para fusionar automaticamente nunha única reconexión as chamadas simultáneas de varios corutinas tras unha desconexión

## Descrición das interfaces

### Estratexias de análise e selección de nodos

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)` e `Peer::parse_many(raws, default_port~, weight?, priority?)`: definen e analizan en lote nodos par, e admiten formatos IPv4, nomes de dominio e `[IPv6]:port`
- `Balance`: `Order`, `Random` e `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)` e `mark_ok(idx)`

### Establecemento de conexións mediante contrapeso e xestor de conexións

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: conxunto de nodos par e configuracións de reexposición e contrapeso
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: realiza chamadas secuenciais segundo a orde seleccionada por `PeerSet` ou chamadas concurrentes mediante contrapeso
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()` e `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)` e `PeerClosed`, co método `message()`

## Probas con contedores locais

Pódese empregar a configuración de contedores do directorio para simular caídas de nodos e cambios en tempo real; véxase [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
