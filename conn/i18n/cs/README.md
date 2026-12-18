# conn

Společný podkladový engine pro navazování spojení pro PostgreSQL i Valkey, který poskytuje plně duplexní potrubí s mikrobatchovým sloučením a Leader-Follower architekturou, pool spojení s mezipamětí a jednorázovým navázáním podle klíče oraz omezený pool spojení se semafory.

Plně duplexní čtení a zápis přes sokety, asynchronní slučování zápisů, hromadné odposlání pomocí `@rt.pause()`, dekódování a distribuce odpovědí Leader-Follower, souběžné zrušení s přeskočením i exkluzivní brána transakcí jsou soustředěny do jednoho balíčku, takže klienti vyšších protokolů se mohou soustředit na analýzu rámčků a sémantickou vrstvu. Podkladový posuvný čtecí buffer `ReadBuf` se nachází v [buf](https://github.com/anydb-run/api/tree/main/buf).

## Příklady použití

V `moon.pkg` importujte:

```moonbit
import {
  "anydb/api/conn",
}
```

Postavte univerzální plně duplexní potrubí na bázi transportní vrstvy a adaptéru pro kódování a dekódování protokolů a znovu využívejte spojení podle adresy uzlu v propojovacím poolu:

```moonbit
// Přizpůsobí protokol toku rámčků požadavků a odpovědí pomocí Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Plně duplexní souběžné provádění; interně se sousední zápisové požadavky automaticky sloučují do mikrobatchů
let reply = pipe.execute(wire_bytes, req)

// Spoje se ukládají do mezipaměti podle adresy; při souběžném prvním navázání se automaticky provede jednorázové sloučení
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Návrh a výkon

- Slučování mikrobatchových zápisů: pod vzájemně vylučovacím zámkem zápisu se nejprve uloží čekající rámče a pomocí `@rt.pause()` se uvolní aktuální časový plánek mikroúlohy; zprávy odeslané souběžnými korutiny ve stejném kole se spojí do jediného zápisu, horní mez stanovuje `WRITE_COALESCE_LIMIT`, čímž se snížuje počet systémových volání a interakcí s edge runtimem
- Konvergence čtení Leader-Follower: ve stejném okamžiku čte datový tok pouze jedna vedoucí korutina, která zprávy postupně předává požadavkům na čele fronty nebo přeskočí zrušené požadavky; před dokončením nebo ukončením probudí dalšího čekajícího, čímž se zabrání soutěži mezi čtenáři a posunu v potrubí
- Exkluzivní brána transakcí: `with_exclusive` blokuje následující běžné souběžné požadavky, dokud transakce nebo hromadná operace nedokončí, čímž se zabrání vložení zápisů jiných korutin do transakčního toku

## Popis rozhraní

### Adaptéry protokolů a plně duplexní potrubí

- `Codec[Req, Resp]` a `StepResult[Resp]`: prostřednictvím `feed`, `step` a `on_fatal` oddělí zpracování fragmentovaného binárního vstupu od určení dokončení požadavku; `StepResult` obsahuje `NeedMore`, `Done(Resp)` a `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: vytvoří plně duplexní propojovací potrubí
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: odešle řádek bajtů nebo přímo napíše do sdíleného `@buf.ByteBuf` a počká na odpověď
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: exkluzivní brána transakcí, jednorázové načtení a odeslání rámčků a čekání na uvolnění zápisové fronty
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: dotazy na stav potrubí a konvergencia při selhání

### Propojovací pooly a klasifikace chyb

- `Pool(is_closed~, close_conn~, closed_error~)`: pool spojení s jednorázovým navázáním podle klíče, nabízí `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()` a `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: omezený pool spojení založený na semaforech, podporuje kontrolu zdraví při vrácení spojení a metody `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()` a `close()`
- `classify_error(err)` a `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): klasifikuje chyby podkladové vrstvy do jednotných kategorií chyb

Zdrojový kód a testy najdete v [conn](https://github.com/anydb-run/api/tree/main/conn).
