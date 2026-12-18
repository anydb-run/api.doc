# conn

Motor i lidhjeve bazë i përbashkët midis PostgreSQL dhe Valkey, që ofron tubacione Leader-Follower me bashkim mikro-batch në dy drejtime, grup keshë lidhjesh me krijim "single-flight" sipas çelësi dhe grup lidhjesh të kufizuar me semafor.

Leximi-shkrimi i soketave në dy drejtime, bashkimi asinkron i shkrimeve, dërgimi batch me `@rt.pause()`, dekodimi dhe shpërndarja e përgjigjeve Leader-Follower, anashkalimi i anullimeve konkurrente si dhe kontrolli ekskluziv i transaksioneve përqendrohen të gjitha në të njëjtën paketë, duke i mundësuar klientit të protokollit të nivelit të lartë të përqendrohet te analizimi i kuadrove dhe shtresa semantike. Tamponi rrjedhës lizues i leximit `ReadBuf` ndodhet në [buf](https://github.com/anydb-run/api/tree/main/buf).

## Shembull përdorimi

Importojeni në `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Ndërtoni një tubacion të përgjithshëm në dy drejtime mbi shtresën e transmetimit dhe përshtatësin e kodimit/dekodimit të protokollit, pastaj ripërdorni lidhjet sipas adresës së nyjës brenda grupit të lidhjeve:

```moonbit
// Përshtat protokollin e kuadrove të kërkesave dhe përgjigjeve përmes Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Ekzekutim konkurrent në dy drejtime; brenda bashkohen automatikisht në mikro-batch shkrimet e kërkesave fqinje
let reply = pipe.execute(wire_bytes, req)

// Keshë lidhjesh sipas adresës; lidhja e parë konkurrente bashkohet automatikisht me "single-flight"
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Projektimi dhe performanca

- Bashkimi mikro-batch i shkrimeve: nën portën e shkruarjes së shkarkuar, kuadrot që duhen dërguar keshohen fillimisht dhe `@rt.pause()` lëshon segmentin aktual të planifikimit të mikro-detyrave; mesazhet e dorëzuara nga korutinat konkurrente të së njëjtës xhiro bashkohen në një shkrim të vetëm. Kufiri i sipërm përcaktohet nga `WRITE_COALESCE_LIMIT`, duke zvogëluar thirrjet e sistemit dhe udhëtimet e ndërveprimit me runtime-un në skaj
- Kongjenca e leximit Leader-Follower: në çdo çast vetëm një korutinë udhëheqëse lexon rrjedhën e transmetimit dhe ia dorëzon me radhë kërkesës në krye të radhës ose anashkalon kërkesat e anuluara; përpara përfundimit ose daljes zgjon pritësin tjetër, duke shmangur konkurrencën midis lexuesve dhe çorientimin e tubacionit
- Kontrolli ekskluziv i transaksioneve: `with_exclusive` bllokon kërkesat e tjera të zakonshme konkurrente derisa transaksioni ose operacioni batch të përfundojë, duke parandaluar që shkrimet e korutinave të tjera të përzihen në rrjedhën e transaksionit

## Shpjegimi i ndërfaqeve

### Përshtatësi i protokollit dhe tubacioni në dy drejtime

- `Codec[Req, Resp]` dhe `StepResult[Resp]`: përmes `feed`, `step` dhe `on_fatal` ndajnë hyrjen binare në pjesë nga përcaktimi i përfundimit të kërkesës; `StepResult` përmban `NeedMore`, `Done(Resp)` dhe `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: krijon një tubacion lidhjeje në dy drejtime
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: dorëzon një feta bajtësh ose shkruan drejtpërdrejt në `@buf.ByteBuf` të përbashkët dhe pret përgjigjen
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: kontrolli ekskluziv i transaksioneve, nxjerrja dhe shtytja e kuadrove hap pas hapi si dhe pritja derisa radha e shkrimeve të bëhet e lirë
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: kontrolli i gjendjes së tubacionit dhe rikuperimi pas dështimit

### Grupi i lidhjeve dhe klasifikimi i gabimeve

- `Pool(is_closed~, close_conn~, closed_error~)`: grup lidhjesh që ripërdor lidhjet me "single-flight" sipas çelësit; ofron `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()` dhe `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: grup i kufizuar lidhjesh me kthim-borrowing, i bazuar në semafor; mbështet kontrollin e shëndetit gjatë kthimit si dhe `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()` dhe `close()`
- `classify_error(err)` dhe `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): i klasifikojnë gabimet e nivelit të ulët në kategori të përbashkëta gabimesh

Kodi burimor dhe testet ndodhen në [conn](https://github.com/anydb-run/api/tree/main/conn).
