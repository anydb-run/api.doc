# conn

Spoločný podkladový engine na prepojenie pre PostgreSQL a Valkey; poskytuje plne duplexné potrubie Leader-Follower s mikrodávkovým slučovaním, vyrovnávaciu pamäť spojení s jednotným naviazaním podľa kľúča a ohraničenú vyrovnávaciu pamäť spojení so semaforom.

Čítanie a zápis cez plne duplexné sokety, asynchrónne slučovanie zápisov, dávkové odosielanie pomocou `@rt.pause()`, dekódovanie a distribúcia odpovedí Leader-Follower, preskočenie súbežne zrušených požiadaviek a exkluzívne riadenie transakcií sú zosrednené v jednom balíku, takže vyšší protokoli klientov sa môžu sústrediť na analýzu rámčekov a sémantickú vrstvu. Podkladová šmyková prúdová čítacia vyrovnávací pamäť `ReadBuf` sa nachádza v [buf](https://github.com/anydb-run/api/tree/main/buf).

## Príklad použitia

Importujte do `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Vytvorte univerzálne plne duplexné potrubie založené na transportnej vrstve a adaptéroch kódovania/dekódovania protokolov a opätovne používajte spojenia podľa adresy uzla vo vyrovnávacej pamäti spojení:

```moonbit
// Prispôsobí tok rámčekov požiadaviek a odpovedí prostredníctvom Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Plne duplexné súbežné vykonávanie; vnútorne sa susedné zápisy požiadaviek automaticky slučujú do mikrodávok
let reply = pipe.execute(wire_bytes, req)

// Ukladá spojenia do vyrovnávacej pamäte podľa adresy; pri prvom súbežnom naviazaní sa automaticky slučia do jediného spojenia
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Návrh a výkon

- Slučovanie mikrodávkových zápisov: v mriežke vzájomného vylúčenia zápisu sa čakajúce rámčeky najprv uložia do vyrovnávacej pamäte a pomocou `@rt.pause()` sa uvoľní aktuálny časový kvantum plánovača mikroúloh; správy odoslané súbežnými korutinami v rovnakom kole sa spoja do jediného zápisu, pričom hornú hranicu určuje `WRITE_COALESCE_LIMIT`; znižuje počet systémových volaní a interakcií s okrajovým runtime prostredím
- Zbiehanie čítania Leader-Follower: v danom okamihu číta prenosový tok iba jedna vedúca korutina; výsledky postupne odovzdáva požiadavke na čele frontu alebo preskakuje zrušené požiadavky; pred dokončením alebo ukončením prebúdza ďalšieho čakajúceho, čím sa predchádza súbežnému preberaniu čitateľmi a narušeniu poradí v potrubí
- Exkluzívne riadenie transakcií: `with_exclusive` blokuje nasledujúce bežné súbežné požiadavky, kým sa transakcia alebo dávková operácia nedokončí, čím sa zabráni vmiešaniu zápisov iných korutín do toku transakcie

## Popis rozhraní

### Adaptéry protokolov a plne duplexné potrubie

- `Codec[Req, Resp]` a `StepResult[Resp]`: prostredníctvom `feed`, `step` a `on_fatal` oddelí vstup binárnych údajov v blokoch od určenia dokončenia požiadavky; `StepResult` obsahuje `NeedMore`, `Done(Resp)`, `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: vytvorí plne duplexné komunikačné potrubie
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: odošle reťazec bajtov alebo priamo napíše do zdieľaného `@buf.ByteBuf` a počká na odpoveď
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: exkluzívne riadenie transakcií, jednorazové načítanie a odoslanie rámčekov a čakanie, kým nie je rad zápisov prázdny
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: skúmanie stavu potrubia a konvergencia pri zlyhaní

### Vyrovnávacie pamäte spojení a klasifikácia chýb

- `Pool(is_closed~, close_conn~, closed_error~)`: vyrovnávacia pamäť spojení s jednotným naviazaním podľa kľúča; poskytuje `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()`, `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: ohraničená vyrovnávacia pamäť spojení na základe semaforov s podporou kontroly zdravia pri vracaní; `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()`, `close()`
- `classify_error(err)` a `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): zaraďuje podkladové chyby do jednotných kategórií chýb

Zdrojový kód a testy nájdete v [conn](https://github.com/anydb-run/api/tree/main/conn).
