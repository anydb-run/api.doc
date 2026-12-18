# demo/db

Eit tilpassingsbibliotek for deteksjon av databasar og hurtigbufferar som dekkjer måla `native`, `wasm` og `wasm-gc`, brukt til å fjerne duplisert tilkoplingskode mellom lokale tenester på kommandolinja og inngangspunkt for edge-funksjonar.

Det registrerer implementasjonane for oppretting av peeresamband og deteksjon for PostgreSQL og Valkey i [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), slik at kjerneforretningspakka held seg utan noko databaseklient-avhengigheit.

## Bruk og grensesnitt

Etter at pakka er importert i `moon.pkg` i vertsinngangspakka, treng han berre å registrerast éin gong ved oppstart av tenesta:

```moonbit
// Registrer kroker for deteksjon av database og hurtigbuffer ved initialisering av tenesta
@demo_db.register()

// Du kan òg sende inn ei tilkoplingsstreng direkte (støttar fleire peernoder skilde med komma) for å køyre deteksjon
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Returverdiane frå grensesnittet følgjer denne konvensjonen:

- Når inndata er tom eller berre består av blanke element, blir `"skipped"` returnert

- Alle peernodene blir analyserte éin etter éin, og anten `@pg.PeerClient::connect` (køyre `SELECT version()`) eller `@vk.PeerClient::connect` (køyre `@vk.ping`) blir kalla. Dersom den første noden ikkje er nåbar, går systemet automatisk vidare til neste node

- Ved vellukka deteksjon blir `"ok: <tekst returnert frå tenesta>"` returnert, ved feil `"err: <feilmelding>"`

Fleire tilkoplingsparametrar (som TLS, timeout og autentisering) tek over frå URI-parsarane i [pg](https://atomgit.com/anydb/api/tree/main/pg) og [vk](https://atomgit.com/anydb/api/tree/main/vk).
