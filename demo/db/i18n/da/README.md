# demo/db

Et tilpasningsbibliotek til detektion af databaser og cachelagring på tværs af målene `native`, `wasm` og `wasm-gc`, som fjerner den gentagne forbindelseskode mellem lokale kommandolinjetjenester og indgangspunkter for edge-funktioner.

Det registrerer implementeringen af peerforbindelse og detektion for PostgreSQL og Valkey i [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), så den centrale forretningspakke forbliver helt uden afhængighed af databaseklienter.

## Brug og grænseflade

Efter import i værtens indgangspakkes `moon.pkg` skal den kun registreres én gang under tjenestens opstart:

```moonbit
// Registrér hooks til detektion af databaser og cachelagring under tjenestens initialisering
@demo_db.register()

// Du kan også direkte overføre forbindelsesstrenge (flere peer-adresser adskilt med komma understøttes) for at udføre detektion
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Grænsefladens returværdier er som følger:

- Hvis indtastningen er tom eller udelukkende består af blanke elementer, returneres `"skipped"`.

- Alle peer-noder analyseres én efter én, hvorefter `@pg.PeerClient::connect` (udfører `SELECT version()`) eller `@vk.PeerClient::connect` (udfører `@vk.ping`) kaldes. Hvis den første node ikke er tilgængelig, skiftes der automatisk til den næste node.

- Ved vellykket detektion returneres `"ok: <serverens svartekst>"`; ved fejl returneres `"err: <fejlmeddelelse>"`.

Flere forbindelsesparametre (såsom TLS, timeout og godkendelse) genbruges fra URI-parserne i [pg](https://atomgit.com/anydb/api/tree/main/pg) og [vk](https://atomgit.com/anydb/api/tree/main/vk).
