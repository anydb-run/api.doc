# demo/db

Isang library para sa pag-detect at pag-angkop ng database at cache sa mga target na `native`, `wasm`, at `wasm-gc`, na ginagamit para alisin ang paulit-ulit na code sa koneksyon sa pagitan ng lokal na serbisyo sa command line at ng mga entry point ng edge function.

Irerehistro nito ang pagtatatag ng koneksyon at pag-detect ng mga peer para sa PostgreSQL at Valkey sa [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), para manatiling walang anumang dependency sa database client ang pangunahing business package.

## Paggamit at interface

Matapos i-import sa `moon.pkg` ng host entry package, kailangan lang itong irehistro nang isang beses sa yugto ng pagsisimula ng serbisyo:

```moonbit
// Irehistro ang mga hook para sa pag-detect ng database at cache habang ini-initialize ang serbisyo
@demo_db.register()

// Maaari ring direktang ipasa ang connection string (sinusuportahan ang maraming peer node address na pinaghihiwalay ng kuwit) para isagawa ang pag-detect
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Ang mga napagkasunduang return value ng interface ay ang mga sumusunod:

- Kapag walang laman ang input o puro blangko ang mga item, ibabalik ang `"skipped"`

- Sunud-sunod na i-parse ang lahat ng peer node at tawagin ang `@pg.PeerClient::connect` (isinasagawa ang `SELECT version()`) o `@vk.PeerClient::connect` (isinasagawa ang `@vk.ping`). Kapag hindi maabot ang unang node, awtomatikong lilipat sa mga susunod na node

- Kapag matagumpay ang pag-detect, ibabalik ang `"ok: <text na ibinalik ng server>"`; kapag nabigo, ibabalik ang `"err: <mensahe ng error>"`

Ang karagdagang mga parameter sa koneksyon (tulad ng TLS, timeout, at authentication) ay muling ginagamit mula sa mga URI parser ng [pg](https://atomgit.com/anydb/api/tree/main/pg) at [vk](https://atomgit.com/anydb/api/tree/main/vk).
