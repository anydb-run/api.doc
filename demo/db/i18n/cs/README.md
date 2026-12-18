# demo/db

Přizpůsobovací knihovna pro detekci databází a mezipamětí napříč cíli `native`, `wasm` a `wasm-gc`, sloužící k odstranění duplicitního kódu pro vytváření spojení mezi místními službami z příkazového řádku a vstupními body okrajových funkcí.

Implementaci vytváření spojení a detekce protějšků pro PostgreSQL a Valkey registruje do [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), díky čemuž zůstává hlavní balíček podnikové logiky zcela bez závislosti na klientovi databáze.

## Použití a rozhraní

Po importování do hostitelského vstupního balíčku prostřednictvím `moon.pkg` stačí registraci provést jednou během fáze spouštění služby:

```moonbit
// Při inicializaci služby zaregistrujte háčky pro detekci databáze a mezipaměti
@demo_db.register()

// Detekci lze spustit i přímým zadáním řetězce připojení (podporuje se více protějšků oddělených čárkami)
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Vrácené hodnoty rozhraní mají následující pravidla:

- Je-li vstup prázdný nebo obsahují pouze prázdné položky, vrátí se `"skipped"`

- Všechny protějšky se zpracují postupně a zavolá se `@pg.PeerClient::connect` (provede se `SELECT version()`) nebo `@vk.PeerClient::connect` (provede se `@vk.ping`); není-li dostupný první protějšek, systém automaticky přejde na další

- Úspěšná detekce vrátí `"ok: <text vrácený serverem>"`, neúspěšná vrátí `"err: <zpráva o chybě>"`

Další parametry připojení (například TLS, časový limit a ověřování) se přebírají z parserů URI knihoven [pg](https://atomgit.com/anydb/api/tree/main/pg) a [vk](https://atomgit.com/anydb/api/tree/main/vk).
