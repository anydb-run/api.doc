# conn

Motor de connexions de baix nivell compartit entre PostgreSQL i Valkey, que ofereix canonades Leader-Follower full-duplex amb combinació de microllots, un grup d'emmagatzematge en memòria per a establiments de connexió independents per clau i un grup de connexions amb semàfors limitats.

Concentra en un sol paquet la lectura i escriptura full-duplex de sòcols, la combinació asincrònica d'escriptures, la descàrrega en lots mitjançant `@rt.pause()`, la descodificació i distribució de respostes Leader-Follower, l'anul·lació concurrent amb omissió i el control exclusiu de transaccions, de manera que els clients de protocol de nivell superior es puguin centrar en l'anàlisi de trames i la capa semàntica. El búfer de lectura per flux lliscant de baix nivell, `ReadBuf`, es troba a [buf](https://github.com/anydb-run/api/tree/main/buf).

## Exemple d'ús

Importeu-lo a `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Construïu una canonada full-duplex genèrica basada en l'adaptador de capa de transport i codificació/decodificació de protocols, i reutilitzeu les connexions segons l'adreça del node dins del grup de connexions:

```moonbit
// Adapta els fluxos de trames de sol·licitud i resposta mitjançant Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Execució concurrent full-duplex; combina automàticament en microllots les escriptures de sol·licituds adjacents
let reply = pipe.execute(wire_bytes, req)

// Emmagatzema les connexions en memòria per adreça; les primeres connexions concurrents es combinen automàticament en una única connexió
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Disseny i rendiment

- Combinació d'escriptures en microllots: sota el bloqueig mutu d'escriptura, s'emmagatzemen temporalment les trames pendents i s'utilitza `@rt.pause()` per cedir el fragment de planificació de la microtasca actual; es combinen els missatges enviats per les corutines concurrents de la mateixa roda en una única escriptura, amb un límit establert per `WRITE_COALESCE_LIMIT`, cosa que redueix les crides al sistema i els viatges d'anada i tornada amb el temps d'execució de vora
- Convergència de lectura Leader-Follower: en cada instant, només una corutina líder llegeix el flux de transport i el lliura seqüencialment a la sol·licitud situada al capçal de la cua o omet les sol·licituds ja cancel·lades; abans de completar-se o sortir, desperta la següent corutina en espera, evitant així la competència entre lectors i el desajust de la canonada
- Control exclusiu de transaccions: `with_exclusive` bloqueja les sol·licituds concurrents normals posteriors fins que la transacció o l'operació en lots convergeixi, impedint que altres corutines introdueixin dades al flux de la transacció

## Documentació de les interfícies

### Adaptadors de protocol i canonades full-duplex

- `Codec[Req, Resp]` i `StepResult[Resp]`: desvinculen l'entrada binària fragmentada de la determinació de la finalització de la sol·licitud mitjançant `feed`, `step` i `on_fatal`; `StepResult` conté `NeedMore`, `Done(Resp)` i `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: crea una canonada de connexió full-duplex
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: envia un fragment de bytes o l'escriu directament en un `@buf.ByteBuf` compartit i espera la resposta
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: control exclusiu de transaccions, extracció i reenviament d'una única trama i espera que la cua d'escriptura quedi lliure
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: consulta de l'estat de la canonada i recuperació davant fallades

### Grups de connexions i classificació d'errors

- `Pool(is_closed~, close_conn~, closed_error~)`: grup de connexions amb reutilització independent per clau; ofereix `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()` i `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: grup de connexions limitat basat en semàfors, amb devolució i comprovació de salut en retornar; admet `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()` i `close()`
- `classify_error(err)` i `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): classifiquen els errors de baix nivell en categories d'error unificades

El codi font i les proves es troben a [conn](https://github.com/anydb-run/api/tree/main/conn).
