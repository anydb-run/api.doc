# log

Perpustakaan log berstruktur rentas platform (menyokong `native`, `wasm`, `wasm-gc`, `js`), tanpa kebergantungan pakej dalaman, dengan masa yang diseragamkan dalam milisaat dan dikekalkan pada satu tempat perpuluhan (cth. `ms=0.3`), menyokong penapisan mengikut skop modul, amaran automatik untuk permintaan/pertanyaan lambat, serta penyepaduan lancar dengan HTTP, `hix` RPC, PostgreSQL dan Valkey.

## Ciri-ciri utama

- **Output selamat rentas platform**: `native`/`js` secara lalai menghantar output ke output standard, manakala `wasm`/`wasm-gc` menggunakan pelaksanaan kosong secara lalai (untuk mengelakkan pengimportan `spectest`); di bawah Cloudflare Workers, [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) memautkan `console.debug`/`log`/`warn`/`error` hos secara automatik.
- **Format masa yang diseragamkan (ms, satu tempat perpuluhan)**: Menggunakan `@exec.now_us()` dan `@log.us_to_ms(...)` untuk mengumpul masa monotonik tahap mikrosaat, kemudian `@log.ms` dan `format_ms` menyeragamkan paparan kepada nilai milisaat dengan satu tempat perpuluhan (cth. `ms=0.3`, `ms=12.0`).
- **Sokongan dwi-format**: Menyokong format `Text` yang mudah dibaca manusia (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) dan format `Json` sebaris (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Tahap skop dan ambang kelambatan**: Menyokong `Level` global (`Debug` / `Info` / `Warn` / `Error` / `Off`), kawalan skop melalui `set_scope_level`, serta `set_slow_ms` atau konfigurasi pemboleh ubah persekitaran (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Penandaan automatik pautan penuh**:
  - **HTTP**: `@mw.TraceLog::with_log()` secara automatik merekodkan kaedah permintaan `[http]` (cth. `GET`/`PUT`/`POST`), laluan, rentetan pertanyaan, kod status, `ok`, IP klien dan masa `ms`.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()` bersama `hix/gen` secara automatik merekodkan nama fungsi `[rpc]`, ID panggilan, parameter permintaan yang dinyahkod (`#derive(Debug)`), status respons dan kod status, ralat perniagaan, `ok` dan masa `ms`.
  - **PostgreSQL**: `@pg` secara automatik merekodkan nod `[pg]`, nama pangkalan data, SQL, senarai parameter, `ok`, ralat dan masa `ms`.
  - **Valkey**: `@vk` secara automatik merekodkan nod `[vk]`, ringkasan arahan atau saluran paip, parameter (kata laluan untuk `AUTH` dan `HELLO ... AUTH` disensitifkan kepada `"***"` secara automatik), `ok`, ralat dan masa `ms`.

## Permulaan pantas

```moonbit
// Inisialisasi kod (tahap lalai ialah Off, untuk mengelakkan kesan terhadap ujian dan penanda aras)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Atau inisialisasi daripada pemboleh ubah persekitaran (cth. LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
