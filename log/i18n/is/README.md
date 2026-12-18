# log

Fjölplattformsbókasafn fyrir skipulagða skrásetningu (styður `native`, `wasm`, `wasm-gc` og `js`), án innri pakkaáheyrna. Allur tími er mældur í millisekúndum með einni tugastöðu (t.d. `ms=0.3`), með stuðningi við síaun eftir einingu og sjálfvirku viðvörunaruppfærslu fyrir hægar beiðnir og hægar fyrirspurnir. Það samþættist einnig HTTP, `hix` RPC, PostgreSQL og Valkey á óaðfinnanlegan hátt.

## Aðaleiginleikar

- **Öryggislegt úttak á öllum plattformum**: `native`/`js` senda sjálfgefið úttak til staðlaðs úttaks, en `wasm`/`wasm-gc` nota sjálfgefið tóma útfærslu (til að forðast innleiðingu á `spectest`). Í Cloudflare Workers tengist það sjálfkrafa gestakerfinu `console.debug`/`log`/`warn`/`error` með [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf).
- **Eitt samræmt snið fyrir tíma (ms, ein tugastafa)**: Með `@exec.now_us()` og `@log.us_to_ms(...)` safnast monotónn tími á míkrósekúndustigi inn, en `@log.ms` og `format_ms` umbreyta honum samræmt í millisekúndur með einni tugastöðu (t.d. `ms=0.3` eða `ms=12.0`).
- **Stuðningur við tvær sniðgerðir**: Styður bæði mannlæsanlega `Text`-sniðgerð (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) og einnar línu `Json`-sniðgerð (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Sviðsstig og mörk fyrir hægar aðgerðir**: Styður almennt `Level` (`Debug` / `Info` / `Warn` / `Error` / `Off`), `set_scope_level` til að stjórna sviðum sérstaklega, sem og `set_slow_ms` eða umhverfisbreytur til stillinga (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Sjálfvirk merking á öllum tengslum**:
  - **HTTP**: `@mw.TraceLog::with_log()` skráir sjálfkrafa `[http]` beiðniaðferð (`GET`/`PUT`/`POST` o.fl.), slóð, fyrirspurnarstreng, stöðukóða, `ok`, IP viðskiptavinar og tíma í `ms`.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()` ásamt `hix/gen` skráir sjálfkrafa `[rpc]` fallnafn, kalls-ID, afkóðuð beiðniargögn (`#derive(Debug)`), svarstöðu og stöðukóða, viðskiptavillu, `ok` og tíma í `ms`.
  - **PostgreSQL**: `@pg` skráir sjálfkrafa `[pg]` hnút, gagnagrunnsnafn, SQL, lista yfir færibreytur, `ok`, villu og tíma í `ms`.
  - **Valkey**: `@vk` skráir sjálfkrafa `[vk]` hnút, samantekt skipunar eða pípu, færibreytur (sjálfkrafa hylur lykilorð fyrir `AUTH` og `HELLO ... AUTH` sem `"***"`), `ok`, villu og tíma í `ms`.

## Hraðbyrjun

```moonbit
// Frumstilling í kóða (sjálfgefið stig er Off, til að forðast áhrif á prófanir og viðmiðanir)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Eða frumstilla úr umhverfisbreytum (t.d. LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
