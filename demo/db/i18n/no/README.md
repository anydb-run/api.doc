# demo/db

Et tilpasningsbibliotek for database- og hurtigbufferdeteksjon på tvers av målene `native`, `wasm` og `wasm-gc`, ment å fjerne duplisert tilkoblingskode mellom lokale kommandolinjetjenester og inngangspunkter for edge-funksjoner.

Det registrerer Peer-tilkoblings- og deteksjonsimplementasjonene for PostgreSQL og Valkey i [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), slik at kjerneforretningspakken holdes fri for avhengigheter til databaseklienter.

## Bruk og grensesnitt

Etter at pakken er importert i vertspakken for inngangspunktet i `moon.pkg`, er det tilstrekkelig å registrere den én gang under oppstart av tjenesten:

```moonbit
// Registrer kroker for deteksjon av database og hurtigbuffer under initialisering av tjenesten
@demo_db.register()

// Du kan også sende inn en tilkoblingsstreng direkte (støtter flere Peer-adresser skilt med komma) for å utføre deteksjon
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Returverdiene for grensesnittet er definert som følger:

- Når inndata er tomme eller består utelukkende av blanke elementer, returneres `"skipped"`

- Alle Peers analyseres én etter én, og `@pg.PeerClient::connect` (utfører `SELECT version()`) eller `@vk.PeerClient::connect` (utfører `@vk.ping`) kalles. Hvis den første Peer-en ikke er tilgjengelig, byttes det automatisk til neste Peer.

- Ved vellykket deteksjon returneres `"ok: <tekst returnert av serveren>"`, og ved feil returneres `"err: <feilmelding>"`

Flere tilkoblingsparametere (som TLS, timeout og autentisering) gjenbrukes fra URI-parserne til [pg](https://atomgit.com/anydb/api/tree/main/pg) og [vk](https://atomgit.com/anydb/api/tree/main/vk).
