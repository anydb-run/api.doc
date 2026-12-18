# log

Monialainen strukturoitu lokikirjasto (tukee `native`, `wasm`, `wasm-gc` ja `js`), ei sisäisiä pakettiriippuvuuksia, kaikki ajat mitataan millisekunteina ja pyöristetään yhteen desimaaliin (esim. `ms=0.3`), tukee suodattamista moduulien laajuuden mukaan, automaattisia hälytyksiä hitaista pyynnöistä ja kyselyistä sekä saumatonta integrointia HTTP:n, `hix` RPC:n, PostgreSQLn ja Valkeyn kanssa.

## Keskeiset ominaisuudet

- **Monialainen turvallinen lähtö**: `native`/`js` lähettävät oletusarvoisesti tiedot standarditulostukseen, kun taas `wasm`/`wasm-gc` käyttävät oletusarvoisesti tyhjää toteutusta (`spectest`-tuonnin välttämiseksi); Cloudflare Workers -ympäristössä [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) liittää automaattisesti isännän `console.debug`/`log`/`warn`/`error` -toiminnot.
- **Yhtenäinen ajanmuoto (ms, yksi desimaali)**: `@exec.now_us()` ja `@log.us_to_ms(...)` keräävät mikrosekuntitarkan monotonisen ajan, jonka `@log.ms` ja `format_ms` renderöivät yhtenäisesti millisekuntiarvoksi yhdellä desimaalilla (esim. `ms=0.3` tai `ms=12.0`).
- **Kahden muodon tuki**: Tukee sekä ihmislukukelpoista `Text`-muotoa (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) että yhden rivin `Json`-muotoa (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Laajuustaso ja hidas-kynnys**: Tukee globaalia `Level`-tasoa (`Debug` / `Info` / `Warn` / `Error` / `Off`), `set_scope_level`-toimintoja laajuuskohtaiseen hallintaan sekä `set_slow_ms`-asetusta tai ympäristömuuttujia (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Kokonaisketjun automaattinen merkitseminen**:
  - **HTTP**: `@mw.TraceLog::with_log()` kirjaa automaattisesti `[http]`-pyynnön metodin (esim. `GET`/`PUT`/`POST`), polun, kyselyparametrit, tilakoodin, `ok`-arvon, asiakkaan IP-osoitteen ja ajan `ms`.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()` yhdessä `hix/gen`-moduulin kanssa kirjaa automaattisesti `[rpc]`-funktion nimen, kutsutunnuksen, desoidut pyyntöparametrit (`#derive(Debug)`), vastauksen tilan ja tilakoodin, liiketoimintavirheen, `ok`-arvon sekä ajan `ms`.
  - **PostgreSQL**: `@pg` kirjaa automaattisesti `[pg]`-solmun, tietokannan nimen, SQL-kyselyn, paramettilistan, `ok`-arvon, virheen ja ajan `ms`.
  - **Valkey**: `@vk` kirjaa automaattisesti `[vk]`-solmun, komennon tai putkistotyön yhteenvedon, parametrit (salaus `AUTH`- ja `HELLO ... AUTH`-parametreissa automaattisesti merkeillä `"***"`), `ok`-arvon, virheen ja ajan `ms`.

## Nopea aloitus

```moonbit
// Alusta koodissa (oletustaso on Off, jotta testit ja vertailut eivät vaikuta)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// tai alusta ympäristömuuttujista (esim. LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
