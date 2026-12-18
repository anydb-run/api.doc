# peer

Biblioteca universal de gestión de conexiones de alta disponibilidad para entornos multipar, que ofrece selección de políticas de equilibrio de carga, retroceso exponencial con enfriamiento y fusible, fusión de reconexión por única vía, establecimiento de conexiones por contrapeso entrelazado y conmutación por fallo idempotente y segura.

Adecuada para escenarios con múltiples nodos par de PostgreSQL, Valkey o cualquier servidor sin estado, desacopla la gestión de conexiones de las políticas de seguridad de lectura y escritura: solo se ejecutan la reconexión y el reintento cuando el llamador indica explícitamente que la operación es idempotente (`retry=true`) y la causa del fallo es una desconexión en la capa de transporte, evitando así la repetición silenciosa de instrucciones de escritura.

## Ejemplos de uso

Importar en `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

Configurar la lista de nodos par, la política de sondeo ponderado suave y el retardo de contrapeso entrelazado:

```moonbit
// Analizar cadenas de nodos par (si no se especifica un puerto, se usa default_port)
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

// Activar retry=true solo para operaciones de solo lectura o idempotentes, permitiendo cambiar al siguiente nodo par y reintentar tras una desconexión
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritmos y rendimiento

- Equilibrio de carga: `Order` permite omitir el ordenamiento en la ruta rápida cuando los pesos son iguales y no hay nodos en enfriamiento; `RoundRobin` implementa sondeo ponderado suave y una ruta rápida constante por nodo, distribuyendo uniformemente el tráfico de mayor peso según su nivel de prioridad; `Random` realiza muestreo basado en la acumulación de pesos distintos de cero
- Retroceso exponencial con enfriamiento: evita los nodos par con fallos consecutivos aplicando tiempos de enfriamiento que se duplican progresivamente, con un límite impuesto por `max_cooldown_ms`; tras una reconexión exitosa, se reinicia el contador de enfriamiento
- Establecimiento de conexiones por contrapeso entrelazado: cuando `hedge_ms` es positivo, si la llamada principal supera el umbral de contrapeso sin establecer la conexión, se activan previamente los nodos de respaldo para competir por la conexión; el primero que lo consiga asume la conexión y cancela la rama más lenta
- Reconexión concurrente por única vía: reutiliza [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) para fusionar automáticamente en una única reconexión las solicitudes simultáneas de reconexión tras desconexión generadas por varias rutinas

## Documentación de la interfaz

### Análisis de nodos y políticas de selección

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: definen y analizan en lote los nodos par, admitiendo formatos IPv4, nombres de dominio y `[IPv6]:port`
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Establecimiento de conexiones por contrapeso y gestor de conexiones

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: conjunto de nodos par y configuraciones de retroceso y contrapeso
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: realiza llamadas secuenciales o concurrentes por contrapeso según la secuencia seleccionada por `PeerSet`
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`; proporciona el método `message()`

## Pruebas con contenedores locales

Se pueden utilizar las configuraciones de contenedores del directorio para simular caídas de nodos y conmutaciones en tiempo real; véase [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
