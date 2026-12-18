# pg

Ósamhliður PostgreSQL-vidskipti utfært í hreinu MoonBit, byggt á sameiginlegum pípuum og flutningslögnum sem styður Native og Cloudflare Workers `cloudflare:sockets` Wasm-GC-markmið.

Styður SCRAM-SHA-256 / MD5 / auðkennissamþykki í hreinu texta, Direct TLS og StartTLS-uppfærslu, samhliða pípuðar beiðnir, `with_tx` einkarétt sjálfvirk afturköllunarviðskipti, faststærðar forþýddan setningacache byggðan á `@lru.Lru`, samsameiningu forþýðinga við cache-miss í einni ferð, `LISTEN` / `NOTIFY` ósamstillta tilkynningarrás, takmarkaðan tengjasafn (`Pool`) og bilunarflutning og hedge-tengingar milli margra jafningja (`PeerClient` og `ReadOnly`).

## Notkunardæmi

Innleiðing í `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Tengist einum PostgreSQL-þjóni með tengistreng og keyrir samhliða fyrirspurnir og viðskipti:

```moonbit
// Byggir stillingar út frá URI og nýtir with_client til að sjá um sjálfvirka lokun
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Samhliða pípunotkun og cache-hit forþýddra setninga innan sömu tengingar
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Einkarétt viðskipti: þegar fall kastar villu eða lendir í ósamstilltri afturköllun er ROLLBACK sent með protect_from_cancel
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Virkjaðu há-framboðsleiðsögn og lesaðeins endurtektir fyrir marga jafningja PostgreSQL-hnúta:

```moonbit
// Styður þáttun á komma-aðskildum fjölhnúta tengistreng og hedge-tengingar
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() umlykur Executor-viðmótið, framkvæmir bilunarflutning og örugga endurtekt þegar flutningur rofnar
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Skriffyrirspurnir verða ekki endurspilaðar í hljóði eftir að tenging rofnar
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Hönnun afkastabætinga

- Sameiginlegur [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` með tvíhliða smáskammtasamruna (`auto_pipeline` er sjálfgefið virkt og hægt er að stilla það eða slökkva á því með `auto_pipeline` og `auto_pipeline_limit`): samhliða beiðnir á sömu tengingu eru sameinaðar í smáskammta í skipulagssneiðum og sendar í skriftum, en svörin eru sett aftur í raðröð í Leader-Follower-lestrarsamforritum
- Stöðvun fyrirspurna utan bands og eftirlitsgeta: `Client` skráir `BackendKeyData` í handabandsfasa og getur sent `CancelRequest` með `cancel_query()` til að stöðva hægar fyrirspurnir á þjóninum. Stuðningur er við tímasetta stöðvun með `cancel_on_timeout` og skráningu á keyrslutíma SQL með `on_query`-krók
- `COPY`-streymisinnflutningur og -útflutningur: samstilltur stuðningur í gegnum einkarás við hópskriftir með `copy_in` og úttak með ramma-fyrir-ramma afturköllum með `copy_out`, ásamt takmörkuðum tengingarpotti `Pool` sem einangrar samhliða viðskipti
- `@lru.Lru`-skyndiminni fyrir undirbúna setningar, afkóðun tvíundarniðurstöðudálka og singleflight-tvítekningarafnám: SQL-setningar með sama formi geyma undirbúin handföng í skyndiminni sem er sneiðað eftir breytu-OID; við fyrstu uppbyggingu og færslu í skyndiminnið eru `result_formats` reiknuð fyrirfram á grundvelli `@pg_proto.supports_binary_result`; við keyrslu úr skyndiminnisfundi er beðið um tvíundarniðurstöðuform fyrir dálka með innbyggða tvíundarafkóðunargetu, en textaform er haldið fyrir sérsniðið `type_map` eða dagsetningar- og tímadálka; við samhliða kaldræsingu sömu SQL-setningar eru beiðnir um undirbúning sameinaðar með `@rt.Waiter`; við brottnám úr skyndiminninu eru `Close(S)`-skilaboðin sameinuð í eina hringferð nýrrar setningar
- Vörn viðskiptaástands: kemur í veg fyrir sendingu beru `BEGIN`-, `COMMIT`- og `ROLLBACK`-skipana utan `with_tx`; ef undantekning verður inni í `with_tx` eða ytri `@rt.race` hættir við, er `ROLLBACK` sent aftur á óafturkallanlegu svæði

## Lýsing á viðmóti

### Stillingar og biðlari fyrir eina vél

- `Config::from_url(url)`: þáttar `postgres://` / `postgresql://` tengistrengi og styður `sslmode` (`prefer` / `allow` stilla `tls_optional` og hverfa aftur í ódulritaða tengingu ef þjónninn hafnar TLS; `require` / `verify-*` krefjast TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` og `auto_pipeline`; `Config` styður auk þess stillingarnar `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` og `dialer`
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: gagnagrind fyrir ósamstilltar tilkynningar, sem inniheldur `pid`, `channel` og `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: takmarkaður ósamstilltur tengingarpottur byggður á semafórum, sem styður `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` og útfærir `Executor`
- `Executor`, `Tx`, `QueryResult` og `Row`: Útfærslueigandi `Executor` þarf aðeins að veita `query` og `simple_query`; `query_one` og `exec` hafa sjálfgefnar útfærslur sem byggja á `query`

### Hágnýjanlegir jafningjaklientar og villutegundir

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: Með `node : Config` er stillingarsniðmát fyrir eina nótu endurnýtað; safn jafningjanóta og töfu- og mótvægisskilyrði eru stýrð af [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: Útfærir `Executor` fyrir lestraleiðsölu og veitir `query_scalar`, svo lagerlógík geti skipt yfir á jafningja-aflestur eða sömu aðalvinnslu
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`, veitir `is_transport()` og `message()` aðgerðir

Kóðun og afkóðun undirliggjandi samskiptareglu má sjá í [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Prófanir í staðbundnum ílátum

Mappan inniheldur tveggja noda PostgreSQL SCRAM-SHA-256 prófunarsvæði, sjá [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Setja `ANYDB_LIVE_DOCKER=1` og keyra `moon test --target native pg` til að framkvæma raunverulegar gagnagrunnar end-to-end samstillingsprófanir.
