# conn

Spodnji povezavni mehanizem, skupen med PostgreSQL in Valkey, ki zagotavlja polnodelovne mikropaketne združevalne cevi Leader-Follower, predpomnilniško povezavno bazen s ključevanjem in omejeni povezavni bazen z semaforji.

V isti paket združuje polnodelovno branje in pisanje vtičnic, asinhrono združevanje zapisov, množično praznjenje z `@rt.pause()`, dekodiranje in distribucijo odzivov Leader-Follower, preskakovanje sočasnih preklicov ter ekskluzivno transakcijsko upravljanje, da se lahko odjemalci višjih protokolov osredotočijo na razčlenjevanje okvirjev in semantično plast. Spodnji drseči bralni predpomnilnik za pretok `ReadBuf` se nahaja v [buf](https://github.com/anydb-run/api/tree/main/buf).

## Primer uporabe

V `moon.pkg` uvozite:

```moonbit
import {
  "anydb/api/conn",
}
```

Na podlagi prenosne plasti in adapterja za kodiranje/dekodiranje protokolov zgradite splošne polnodelovne cevi ter v povezavnem bazenu povezave ponovno uporabite glede na naslov vozlišča:

```moonbit
// Z Codec prilagodite protokola pretokov zahtevkov in odzivnih okvirjev
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Polnodelovno sočasno izvajanje; notranje se sosednji zapisi zahtevkov samodejno mikropaketno združijo
let reply = pipe.execute(wire_bytes, req)

// Povezave se predpomnijo glede na naslov; prva sočasna povezava se samodejno združi v eno
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Zasnova in zmogljivost

- Združevanje mikropaketnih zapisov: pod vzajemno izključevalno zapisno vrato se pričakovani okvirji najprej predpomnijo, `@rt.pause()` pa prepusti trenutni mikronalogo razporejevalniku. V istem krogu sočasne goroute sporočila združijo v en sam zapis; zgornjo mejo določa `WRITE_COALESCE_LIMIT`, s čimer se zmanjša število sistemskih klicev in prenosov med robnimi izvajalci.
- Zbiranje branj Leader-Follower: v istem trenutku prenosni pretok bere le ena vodilna gorouta, ki sporočila zaporedoma posreduje zahtevku na vrhu vrste ali preskoči preklicane zahtevke. Pred končanjem ali izhodom prebudi naslednjega čakajočega, s čimer se preprečita tekmovanje med bralci in zamik v cevi.
- Ekskluzivno transakcijsko upravljanje: `with_exclusive` blokira nadaljnje običajne sočasne zahtevke, dokler se transakcija ali množična operacija ne konča, in s tem preprečuje, da bi se zapisi drugih gorout vmešali v transakcijski pretok.

## Opis vmesnikov

### Protokolni adapterji in polnodelovne cevi

- `Codec[Req, Resp]` in `StepResult[Resp]`: prek `feed`, `step` in `on_fatal` ločita deljeni binarni vhodni pretok od ugotavljanja zaključka zahtevka; `StepResult` vsebuje `NeedMore`, `Done(Resp)` in `Failed(Error)`.
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: ustvari polnodelovno povezavno cev.
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: odda rezino bajtov ali neposredno zapiše v skupni `@buf.ByteBuf` ter počaka na odziv.
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: ekskluzivno transakcijsko upravljanje, enočni poteg in pošiljanje okvirja ter čakanje, da postane pisalna vrsta prazna.
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: preverjanje stanja cevi in obvladovanje okvar.

### Povezavni bazeni in razvrščanje napak

- `Pool(is_closed~, close_conn~, closed_error~)`: povezavni bazen s ključevanjem in ponovno uporabo posameznih povezav; zagotavlja `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()` in `length()`.
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: omejeni povezavni bazen s semaforji za izposojo in vračilo; podpira preverjanje ustreznosti pri vračilu ter `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()` in `close()`.
- `classify_error(err)` in `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): spodnje napake razvrstita v enotne kategorije napak.

Viri in preizkusi so na [conn](https://github.com/anydb-run/api/tree/main/conn).
