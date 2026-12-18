# demo/db

Ett adapterbibliotek för databas- och cachedetektering över målen `native`, `wasm` och `wasm-gc`, avsett att eliminera duplicerad anslutningskod mellan lokala kommandoradstjänster och ingångar för edge-funktioner.

Det registrerar implementationen för att etablera anslutningar till och detektera peer-noder för PostgreSQL och Valkey i [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), så att kärnverksamhetspaketet förblir helt utan beroenden på databasklienter.

## Användning och gränssnitt

Efter import i värdens startpaket `moon.pkg` räcker det att registrera en gång i tjänstens startfas:

```moonbit
// Registrera hookar för databas- och cachedetektering när tjänsten initieras
@demo_db.register()

// Det går även att direkt skicka in en anslutningssträng (stöder flera peer-nodadresser separerade med kommatecken) för att utföra detekteringen
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Gränssnittets returvärden följer denna konvention:

- Om indata är tom eller endast består av blanka poster returneras `"skipped"`

- Alla peer-noder tolkas i tur och ordning och `@pg.PeerClient::connect` (kör `SELECT version()`) eller `@vk.PeerClient::connect` (kör `@vk.ping`) anropas; om den första noden inte är nåbar växlas automatiskt vidare till efterföljande noder

- Vid lyckad detektering returneras `"ok: <serverns svarstext>"`, och vid misslyckande returneras `"err: <felmeddelande>"`

Fler anslutningsparametrar (såsom TLS, tidsgränser och autentisering) återanvänds från URI-parserna i [pg](https://atomgit.com/anydb/api/tree/main/pg) och [vk](https://atomgit.com/anydb/api/tree/main/vk).
