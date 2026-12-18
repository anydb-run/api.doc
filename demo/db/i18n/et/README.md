# demo/db

`native`, `wasm` ja `wasm-gc` sihtmärkidevaheline andmebaasi ning vahemälu tuvastamise kohandamiskiri, mis kõrvaldab korduvad ühenduskoodid käsurea kohalike teenuste ja servafunktsioonide sissepääsude vahel.

See registreerib PostgreSQLi ja Valkey vastaspoolte ühenduse loomise ning tuvastamise rakenduse [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe) alla, võimaldades põhiteenuse pakendil jääda ilma andmebaasi kliendi sõltuvustest.

## Kasutamine ja liides

Pärast sisseviimist hosti sissepääsupakendi `moon.pkg` faili tuleb see teenuse käivitamise ajal üks kord registreerida:

```moonbit
// Registreeri andmebaasi ja vahemälu tuvastamise konksud teenuse inicialiseerimisel
@demo_db.register()

// Tuvastuse käivitamiseks võib ka otse edastada ühendusstringi (toetab komaga eraldatud mitut vastaspoolte aadressi)
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Liidese tagastusväärtuste kokkulepped on järgmised:

- Kui sisend on tühi või koosneb üksnes tühikutest, tagastatakse `"skipped"`

- Kõik vastaspoolte aadressid töödeldakse järjest ning kutsutakse esile `@pg.PeerClient::connect` (täidab `SELECT version()`) või `@vk.PeerClient::connect` (täidab `@vk.ping`). Kui esimene sõlm ei ole saavutatav, lülitutakse automaatselt järgmisele sõlmele

- Edukas tuvastus tagastab `"ok: <serveri vastuse tekst>"`, ebaõnnestunud aga `"err: <veateade>"`

Lisaparametrid, nagu TLS, ajapiirangud ja autentimine, pärinevad [pg](https://atomgit.com/anydb/api/tree/main/pg) ja [vk](https://atomgit.com/anydb/api/tree/main/vk) URI-tõlgendajatest.
