# demo/db

Duomenų bazių ir talpyklų aptikimo pritaikymo biblioteka, apimanti `native`, `wasm` ir `wasm-gc` tikslus, skirta pašalinti pasikartojantį jungties kodą tarp komandų eilutės vietinių paslaugų ir pakraščio funkcijų įėjimo taškų.

Ji registruoja PostgreSQL ir Valkey lygiaverčių mazgų jungties užmezgimo ir aptikimo funkcijas kataloge [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), kad pagrindinis verslo paketas išliktų be jokios duomenų bazių kliento priklausomybės.

## Naudojimas ir sąsajos

Įtraukus į šeimininko įėjimo paketo `moon.pkg`, pakanka vieną kartą užregistruoti paslaugos paleidimo etape:

```moonbit
// Paslaugos inicijavimo metu užregistruokite duomenų bazės ir talpyklos aptikimo kabliukus
@demo_db.register()

// Taip pat galima tiesiogiai perduoti jungties eilutę (palaikomi kableliais atskirti kelių lygiaverčių mazgų adresai) ir atlikti aptikimą
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Sąsajos grąžinamų reikšmių konvencija:

- Kai įvestis tuščia arba sudaryta vien iš tuščių elementų, grąžinama `"skipped"`

- Nuosekliai analizuojami visi lygiaverčiai mazgai ir kviečiama `@pg.PeerClient::connect` (vykdomas `SELECT version()`) arba `@vk.PeerClient::connect` (vykdomas `@vk.ping`); jei pirmasis mazgas nepasiekiamas, automatiškai pereinama prie kito mazgo

- Sėkmingas aptikimas grąžina `"ok: <serverio grąžintas tekstas>"`, o nepavykus – `"err: <klaidos pranešimas>"`

Papildomi jungties parametrai (pvz., TLS, laukimo ribos ir autentifikavimas) perimami iš [pg](https://atomgit.com/anydb/api/tree/main/pg) ir [vk](https://atomgit.com/anydb/api/tree/main/vk) URI analizatorių.
