# log

Pustaka log terstruktur lintas platform (mendukung `native`, `wasm`, `wasm-gc`, `js`), tanpa dependensi paket internal, durasi diseragamkan dalam satuan milidetik dengan satu angka desimal (misalnya `ms=0.3`), mendukung pemfilteran berdasarkan cakupan modul, eskalasi peringatan otomatis untuk permintaan/kueri lambat, serta integrasi mulus dengan HTTP, RPC `hix`, PostgreSQL, dan Valkey.

## Fitur utama

- **Output aman lintas platform**: `native`/`js` secara default menuliskan ke output standar, `wasm`/`wasm-gc` secara default menggunakan implementasi kosong (menghindari impor `spectest`); di Cloudflare Workers, [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) secara otomatis memuat `console.debug`/`log`/`warn`/`error` dari host.
- **Format durasi seragam (ms, satu angka desimal)**: Menggunakan `@exec.now_us()` dan `@log.us_to_ms(...)` untuk mengumpulkan durasi monotonik tingkat mikrosekon, lalu `@log.ms` dan `format_ms` merendernya secara seragam menjadi nilai milidetik dengan satu angka desimal (misalnya `ms=0.3`, `ms=12.0`).
- **Dukungan format ganda**: Mendukung `Text` yang mudah dibaca manusia (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) dan `Json` satu baris (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Tingkat cakupan dan ambang batas lambat**: Mendukung `Level` global (`Debug` / `Info` / `Warn` / `Error` / `Off`), kontrol per-domain melalui `set_scope_level`, serta konfigurasi melalui `set_slow_ms` atau variabel lingkungan (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Penandaan otomatis di seluruh tumpukan**:
  - **HTTP**: `@mw.TraceLog::with_log()` secara otomatis mencatat metode permintaan `[http]` (`GET`/`PUT`/`POST` dst.), jalur, string kueri, kode status, `ok`, IP klien, dan durasi `ms`.
  - **RPC `hix`**: `@core.RpcConfig::default().with_log()` bekerja sama dengan `hix/gen` secara otomatis mencatat nama fungsi `[rpc]`, ID panggilan, parameter permintaan yang telah didekodekan (`#derive(Debug)`), status dan kode respons, kesalahan bisnis, `ok`, dan durasi `ms`.
  - **PostgreSQL**: `@pg` secara otomatis mencatat node `[pg]`, nama database, SQL, daftar parameter, `ok`, kesalahan, dan durasi `ms`.
  - **Valkey**: `@vk` secara otomatis mencatat node `[vk]`, ringkasan perintah atau pipeline, parameter (kata sandi pada `AUTH` dan `HELLO ... AUTH` secara otomatis disensitisasi menjadi `"***"`), `ok`, kesalahan, dan durasi `ms`.

## Panduan cepat

```moonbit
// Inisialisasi kode (tingkat default adalah Off, agar tidak memengaruhi pengujian dan benchmark)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Atau inisialisasi dari variabel lingkungan (misalnya LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
