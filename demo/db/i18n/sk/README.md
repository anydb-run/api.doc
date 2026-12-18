# demo/db

Knihovna na prispôsobenie detekcie databáz a vyrovnávacích pamätí pre ciele `native`, `wasm` a `wasm-gc`, ktorá odstraňuje duplicitný kód na vytváranie pripojení medzi lokálnou službou príkazového riadka a vstupnými bodmi okrajových funkcií.

Implementáciu vytvárania a detekcie spojenia s peermi PostgreSQL a Valkey registruje do [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), takže hlavný obchodný balík nezachováva žiadnu závislosť od databázových klientov.

## Použitie a rozhranie

Po importovaní do vstupného balíka hostiteľa v súbore `moon.pkg` ho stačí raz zaregistrovať počas spúšťania služby:

```moonbit
// Počas inicializácie služby zaregistrujte háčiky na detekciu databázy a vyrovnávacej pamäte
@demo_db.register()

// Na vykonanie detekcie možno priamo odovzdať aj reťazec pripojenia (podporuje sa viacero adries peerov oddelených čiarkami)
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Konvencia návratových hodnôt rozhrania je nasledujúca:

- Ak je vstup prázdny alebo obsahujú všetky položky iba medzery, vráti sa `"skipped"`

- Postupne sa analyzujú všetky peerové uzly a zavolá sa `@pg.PeerClient::connect` (vykoná sa `SELECT version()`) alebo `@vk.PeerClient::connect` (vykoná sa `@vk.ping`). Ak je prvý uzol nedosiahnuteľný, automaticky sa prejde na nasledujúci uzol.

- Pri úspešnej detekcii sa vráti `"ok: <text vrátený serverom>"`, pri zlyhaní sa vráti `"err: <správa o chybe>"`

Ďalšie parametre pripojenia (napríklad TLS, časový limit a overovanie) sa preberajú z parserov URI knižníc [pg](https://atomgit.com/anydb/api/tree/main/pg) a [vk](https://atomgit.com/anydb/api/tree/main/vk).
