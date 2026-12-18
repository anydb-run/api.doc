# log

Vairākplatformu strukturētas žurnālošanas bibliotēka (atbalsta `native`, `wasm`, `wasm-gc`, `js`), bez iekšējām pakotņu atkarībām; ilgums vienoti milisekundēs ar vienu decimālo ciparu (piemēram, `ms=0.3`), atbalsta filtrēšanu pēc moduļa tvēruma, automātisku trauksmes līmeņa paaugstināšanu lēniem pieprasījumiem/vaicājumiem un bezšuvju integrāciju ar HTTP, `hix` RPC, PostgreSQL un Valkey.

## Galvenās īpašības

- **Droša izvade starpplatformu vidē**: `native`/`js` pēc noklusējuma izvada uz standarta izvadi, `wasm`/`wasm-gc` pēc noklusējuma izmanto tukšu implementāciju (lai izvairītos no `spectest` importa); Cloudflare Workers vidē [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) automātiski pievieno saimnieka `console.debug`/`log`/`warn`/`error`.
- **Vienots ilguma formāts (ms, ar vienu decimālo ciparu)**: ar `@exec.now_us()` un `@log.us_to_ms(...)` palīdzību iegūst mikrosekunžu līmeņa monotonu ilgumu, ko `@log.ms` un `format_ms` vienoti attēlo kā milisekundes vērtību ar vienu decimālo ciparu (piemēram, `ms=0.3`, `ms=12.0`).
- **Divu formātu atbalsts**: atbalsta cilvēkam lasāmu `Text` (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) un vienas rindas `Json` (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Tvēruma līmenis un lēnā koeficienta slieksnis**: atbalsta globālu `Level` (`Debug` / `Info` / `Warn` / `Error` / `Off`), `set_scope_level` dalījumu kontroli, kā arī `set_slow_ms` vai vides mainīgo konfigurāciju (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Automātiska marķēšana visā ķēdē**:
  - **HTTP**: `@mw.TraceLog::with_log()` automātiski reģistrē `[http]` pieprasījuma metodi (`GET`/`PUT`/`POST` u.c.), ceļu, vaicājuma virkni, statusa kodu, `ok`, klienta IP un ilgumu `ms`.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()` kopā ar `hix/gen` automātiski reģistrē `[rpc]` funkcijas nosaukumu, izsaukuma ID, atkodotos pieprasījuma parametrus (`#derive(Debug)`), atbildes statusu un statusa kodu, biznesa kļūdu, `ok` un ilgumu `ms`.
  - **PostgreSQL**: `@pg` automātiski reģistrē `[pg]` mezglu, datubāzes nosaukumu, SQL, parametru sarakstu, `ok`, kļūdu un ilgumu `ms`.
  - **Valkey**: `@vk` automātiski reģistrē `[vk]` mezglu, komandas vai konveijera kopsavilkumu, parametrus (automātiski maskē `AUTH` un `HELLO ... AUTH` paroles uz `"***"`), `ok`, kļūdu un ilgumu `ms`.

## Ātrā sākšana

```moonbit
// Koda inicializācija (noklusējuma līmenis ir Off, lai neietekmētu testus un veiktspējas mērījumus)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Vai arī inicializēt no vides mainīgajiem (piem., LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
