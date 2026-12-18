# conn

Inžinjerij veza na niskoj razini koji se dijeli između PostgreSQLa i Valkeyja; pruža potpuno dupleksne mikropakete s objedinjavanjem u Leader-Follower cjevovodima, predmemorizirani bazen veza s pojedinačnim uspostavljanjem po ključu te ograničeni semaforom bazen veza.

Čitanje i pisanje potpuno dupleksnih utičnica, asinkrono objedinjavanje pisanja, grupno pražnjenje putem `@rt.pause()`, dekodiranje i distribucija odgovora u modelu Leader-Follower, istodobno otkazivanje i preskakanje te ekskluzivno upravljanje transakcijama objedinjeni su u istom paketu, tako da se klijenti viših protokola mogu usredotočiti na analizu okvira i semantički sloj. Nižerazinska klizna predmemorija za kontinuirano čitanje `ReadBuf` nalazi se u [buf](https://github.com/anydb-run/api/tree/main/buf).

## Primjer uporabe

Uvesti u `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Izgraditi opći potpuno dupleksni cjevovod na temelju transportnog sloja i adaptera za kodiranje/dekodiranje protokola te ponovno rabiti veze prema adresi čvora u bazenu veza:

```moonbit
// Prilagodba protokola za tokove okvira zahtjeva i odgovora putem Codec-a
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Potpuno dupleksno istodobno izvršavanje; susjedni zahtjevi automatski se objedinjuju u mikropakete pri pisanju
let reply = pipe.execute(wire_bytes, req)

// Predmemoriranje veza prema adresi; prva istodobna veza automatski se objedinjuje
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Dizajn i performanse

- Objedinjavanje mikropaketa pri pisanju: pod zaštitnim mehanizmom uzajamnog isključivanja pisanja prvo se predmemoriziraju okviri spremni za slanje, a `@rt.pause()` oslobađa trenutačnu vremensku jedinicu raspoređivanja mikrozadataka; poruke koje su istodobne gorutine poslale u istoj rundi spajaju se u jedno pisanje, pri čemu je gornja granica ograničena parametrom `WRITE_COALESCE_LIMIT`, čime se smanjuju pozivi sustavu i interakcije u oba smjera tijekom izvršavanja na rubu
- Usklađivanje čitanja u modelu Leader-Follower: u svakom trenutku samo jedna vodeća gorutina čita tok prijenosa te redom dostavlja podatke zahtjevu na čelu reda ili preskače već otkazane zahtjeve; prije dovršetka ili izlaska budi sljedeću gorutinu koja čeka, čime se izbjegavaju nadmetanja među čitačima i pomaci u cjevovodu
- Ekskluzivno upravljanje transakcijama: `with_exclusive` blokira naknadne obične istodobne zahtjeve dok se transakcija ili grupna operacija ne dovrši, sprječavajući da se pisanja drugih gorutina umiješaju u tok transakcije

## Opis sučelja

### Adapteri protokola i potpuno dupleksni cjevovodi

- `Codec[Req, Resp]` i `StepResult[Resp]`: putem `feed`, `step` i `on_fatal` odvajaju ulaz u binarnim dijelovima od utvrđivanja dovršetka zahtjeva; `StepResult` sadržava `NeedMore`, `Done(Resp)` i `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: stvara potpuno dupleksni cjevovod veze
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: šalju presjek bajtova ili izravno pišu u zajednički `@buf.ByteBuf` te čekaju odgovor
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: ekskluzivno upravljanje transakcijama, jednokoračno izvlačenje i slanje okvira te čekanje da se red za pisanje isprazni
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: provjeravaju stanje cjevovoda i rješavaju kvarove

### Bazen veza i klasifikacija pogrešaka

- `Pool(is_closed~, close_conn~, closed_error~)`: bazen veza s pojedinačnim uspostavljanjem i ponovnom uporabom po ključu; pruža `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()` i `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: ograničeni bazen veza na temelju semafora s posudovanjem i vraćanjem; podržava provjeru ispravnosti pri vraćanju te `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()` i `close()`
- `classify_error(err)` i `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): svrstavaju pogreške na niskoj razini u jedinstvene kategorije pogrešaka

Izvorni kod i testovi nalaze se u [conn](https://github.com/anydb-run/api/tree/main/conn).
