# conn

Engineya girêdanê ya bingehîn ku di navbera PostgreSQL û Valkey de tê parvekirin; kanala Leader-Follower ya dualî ya bi yekxistina mikropaketan, koma cache-ê ya girêdanê ya bi awayê single-flight li gorî kilîtê, û koma girêdanê ya bi semafonên sînordarkirî peyda dike.

Xwendin û nivîsandina dualî ya soketan, yekxistina nivîsandinên asînkron, şuştina komî bi `@rt.pause()`, şîfrekirin û belavkirina bersivên Leader-Follower, paşguhkirina hevdemiyê ya betalkirinan û kontrola deriyê exklûzîf yê tranzaksiyonê hemû di heman pakêtê de tên komkirin, da ku xerîdarên protokola jorîn tenê li ser analîza çarçoveyan û qata semantîk bisekinin. Buffera xwendina herikbar a bingehîn `ReadBuf` li [buf](https://github.com/anydb-run/api/tree/main/buf) ye.

## Mînaka bikaranînê

Di `moon.pkg` de tê bûxerîn:

```moonbit
import {
  "anydb/api/conn",
}
```

Li ser bingeha qata veguhastinê û adaptora kodkirin/şîfrekirina protokolê kanaleke dualî ya giştî ava bikin û di koma girêdanê de girêdanan li gorî navnîşana girtî jê ve bigirin:

```moonbit
// Bi Codecê protokola herikîna çarçoveyên daxwaz û bersivan adapte bikin
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Bi awayê dualî û hevdemî bimeşînin; di hundirê de nivîsandina daxwazên nêzîk bi yekxistina otomatîk a mikropaketan tê kirin
let reply = pipe.execute(wire_bytes, req)

// Girêdanan li gorî navnîşanê di cacheê de bihêlin; di hevdemiyê de girêdana yekem bi awayê single-flight tê yekxistin
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Sêwiran û performans

- Yekxistina nivîsandina mikropaketan: Di bin deriyê hevdemî ya nivîsandinê de çarçoveyên ku dê bên şandin berî her tiştî di cacheê de tên hilanîn û bi `@rt.pause()` qata dema xebata mîkro ya niha tê devjêberdan; peyamên ku ji koroûtînên hevdem ên hême dorê hatine şandin di yek nivîsandina tenê de tên yekxistin, sînorê jorîn bi `WRITE_COALESCE_LIMIT` tê diyarkirin, gaziyên pergalê û rêçûyên danûstandinê di dema xebatên dawî de kêm dike
- Hevberxwendina xwendina Leader-Follower: Di heman demê de tenê koroûtîneke rêber herikîna veguhastinê dixwîne, peyaman bi rêzê dide daxwaza ser safê an daxwazên betalkirî paşguh dike; berî qedandinê an derketinê kesê din ê li bendê ye hişyar dike, da ku pevçûna xwendevanên hevdem û nehevsengbûna kanalê pêşî were girtin
- Kontrola deriyê exklûzîf yê tranzaksiyonê: `with_exclusive` daxwazên hevdem ên asayî yên paşîn asteng dike heta ku tranzaksiyon an operasyona komî biqede, da ku nivîsandina koroûtînên din nekeve nav herikîna tranzaksiyonê

## Şîroveya navgînan

### Adaptora protokolê û kanala dualî

- `Codec[Req, Resp]` û `StepResult[Resp]`: Bi `feed`, `step` û `on_fatal` têketina bînarî ya parçeyî ji diyarkirina temamkirina daxwazê veqetînin; `StepResult` xwedî `NeedMore`, `Done(Resp)` û `Failed(Error)` e
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: Kanaleke girêdanê ya dualî diafirîne
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: Parçeyên byteyan dişînin an jî rasterast `@buf.ByteBuf`-a parvekirî dinivîsin û li bendê ya bersivê dimînin
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: Kontrola deriyê exklûzîf yê tranzaksiyonê, girtin û şandina çarçoveyan gav bi gav, û bendana valabûna safê nivîsandinê
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: Pirsîna rewşa kanalê û hevbexşandina têkçûnan

### Koma girêdanê û dabeşkirina xeletiyê

- `Pool(is_closed~, close_conn~, closed_error~)`: Koma girêdanê ya bi awayê single-flight li gorî kilîtê; `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()` û `length()` peyda dike
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: Koma girêdanê ya sînordarkirî ya li ser bingeha semafonê, ku vegerandina girêdanan û kontrola tenduristiya wan piştgirî dike; herwiha `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()` û `close()` peyda dike
- `classify_error(err)` û `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): Xeletiyên bingehîn li gorî kategoriyeke yekpare ya xeletiyê veqetînin

Ji bo koda çavkanî û ceribandinan li [conn](https://github.com/anydb-run/api/tree/main/conn) binêre.
