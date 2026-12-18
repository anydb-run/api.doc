# log

Çoxplatformalı strukturlaşdırılmış loq kitabxanası (`native`, `wasm`, `wasm-gc`, `js` dəstəyi ilə), daxili paket asılılığı olmadan, müddət vahid olaraq millisaniyə ilə və bir ondalıq rəqəmlə göstərilir (məsələn, `ms=0.3`), modul əhatə dairəsinə görə filtrasiyanı, yavaş sorğuların avtomatik xəbərdarlığa yüksəldilməsini dəstəkləyir və HTTP, `hix` RPC, PostgreSQL və Valkey ilə problemsiz inteqrasiya olunur.

## Əsas xüsusiyyətlər

- **Çoxplatformalı təhlükəsiz çıxış**: `native`/`js` defolt olaraq standart çıxışa yazır, `wasm`/`wasm-gc` defolt olaraq boş implementasiyadır (`spectest` importunun əlavə olunmaması üçün); Cloudflare Workers mühitində [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) tərəfindən hostun `console.debug`/`log`/`warn`/`error` funksiyaları avtomatik qoşulur.
- **Vahid müddət formatı (ms, bir ondalıq rəqəmlə)**: `@exec.now_us()` və `@log.us_to_ms(...)` vasitəsilə mikrosaniyə səviyyəli monoton müddət toplanır, `@log.ms` və `format_ms` tərəfindən bir ondalıq rəqəm saxlanılan millisaniyə dəyərlərinə (məsələn, `ms=0.3`, `ms=12.0`) vahid şəkildə render olunur.
- **İki formatın dəstəyi**: insan tərəfindən oxuna bilən `Text` (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) və tək sətirli `Json` (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`) dəstəklənir.
- **Əhatə dairəsi səviyyəsi və yavaşlıq həddi**: qlobal `Level` (`Debug` / `Info` / `Warn` / `Error` / `Off`), `set_scope_level` ilə sahə üzrə idarəetmə, həmçinin `set_slow_ms` və ya mühit dəyişənləri ilə konfiqurasiya (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`) dəstəklənir.
- **Bütün zəncir boyu avtomatik instrumentasiya**:
  - **HTTP**: `@mw.TraceLog::with_log()` avtomatik olaraq `[http]` sorğu metodunu (`GET`/`PUT`/`POST` və s.), yolu, sorğu sətrini, status kodunu, `ok` dəyərini, müştəri IP ünvanını və müddəti `ms` qeyd edir.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()` `hix/gen` ilə birlikdə `[rpc]` funksiya adını, çağırış ID-sini, dekod olunmuş sorğu parametrlərini (`#derive(Debug)`), cavab statusunu və status kodunu, biznes xətalarını, `ok` dəyərini və müddəti `ms` avtomatik qeyd edir.
  - **PostgreSQL**: `@pg` avtomatik olaraq `[pg]` nodu, verilənlər bazası adını, SQL-i, parametr siyahısını, `ok` dəyərini, xətaları və müddəti `ms` qeyd edir.
  - **Valkey**: `@vk` avtomatik olaraq `[vk]` nodu, əmr və ya pipeline xülasəsini, parametrləri (`AUTH` və `HELLO ... AUTH` parolları avtomatik `"***"` şəklində maskalanır), `ok` dəyərini, xətaları və müddəti `ms` qeyd edir.

## Sürətli başlanğıc

```moonbit
// Kodla inisializasiya (defolt səviyyə Off-dur, testlərə və bençmarklara təsir etməmək üçün)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Və ya mühit dəyişənlərindən inisializasiya (məsələn, LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
