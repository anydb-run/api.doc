# log

Kelių platformų struktūruotų žurnalų biblioteka (palaiko `native`, `wasm`, `wasm-gc` ir `js`), neturinti jokių vidinių paketų priklausomybių; laikas vienodai matuojamas milisekundėmis ir apvalinamas iki vieno skaitmens po kablelio (pvz., `ms=0.3`); palaiko filtravimą pagal modulio apimtį, automatinį lėtų užklausų/lėtų užklausų duomenyse įspėjimų lygio didinimą ir sklandžiai integruojasi su HTTP, `hix` RPC, PostgreSQL bei Valkey.

## Pagrindinės funkcijos

- **Saugus išvestis kelioms platformoms**: `native`/`js` pagal nutylėjimą rašo į standartinę išvestį, o `wasm`/`wasm-gc` pagal nutylėjimą naudoja tuščią įgyvendinimą (kad nebūtų importuojamas `spectest`); naudojant Cloudflare Workers, [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) automatiškai prijungia priimančiosios aplinkos `console.debug`/`log`/`warn`/`error`.
- **Vieningas laiko formatas (ms, su vienu skaitmeniu po kablelio)**: naudojant `@exec.now_us()` ir `@log.us_to_ms(...)` surenkamas mikrosekundžių tikslumo monotoniškai didėjantis laikas, o `@log.ms` ir `format_ms` jį vienodai pateikia milisekundėmis su vienu skaitmeniu po kablelio (pvz., `ms=0.3`, `ms=12.0`).
- **Dviejų formatų palaikymas**: galima naudoti žmogui skaitomą `Text` formatą (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) ir vienos eilutės `Json` formatą (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Apimties lygis ir lėtų užklausų slenkstinė vertė**: galima nustatyti bendrąjį `Level` lygį (`Debug` / `Info` / `Warn` / `Error` / `Off`), su `set_scope_level` valdyti atskiras apimtis, taip pat nustatyti `set_slow_ms` arba naudoti aplinkos kintamuosius (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Visos grandinės automatinis žymėjimas**:
  - **HTTP**: `@mw.TraceLog::with_log()` automatiškai registruoja `[http]` užklausos metodą (`GET`/`PUT`/`POST` ir kt.), kelią, užklausos parametrus, būsenos kodą, `ok`, kliento IP adresą ir laiką `ms`.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()` kartu su `hix/gen` automatiškai registruoja `[rpc]` funkcijos pavadinimą, kvietimo ID, dekodertus užklausos parametrus (`#derive(Debug)`), atsakymo būseną ir būsenos kodą, verslo klaidas, `ok` bei laiką `ms`.
  - **PostgreSQL**: `@pg` automatiškai registruoja `[pg]` mazgą, duomenų bazės pavadinimą, SQL, parametrų sąrašą, `ok`, klaidas ir laiką `ms`.
  - **Valkey**: `@vk` automatiškai registruoja `[vk]` mazgą, komandos arba partijos santrauką, parametrus (slaptažodžius iš `AUTH` ir `HELLO ... AUTH` automatiškai pakeičia į `"***"`), `ok`, klaidas ir laiką `ms`.

## Greita pradžia

```moonbit
// Kodo inicijavimas (pagal nutylėjimą lygis yra Off, kad nebūtų paveikti testai ir našumo matavimai)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// arba inicijavimas iš aplinkos kintamųjų (pvz., LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
