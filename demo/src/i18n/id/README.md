# demo/app

Paket inti perakitan rute untuk aplikasi contoh full-stack lintas target, mendukung eksekusi di Native dan Cloudflare Workers.

Mengintegrasikan layanan RPC `/todo` dan `/probe` yang dihasilkan oleh generator kode, endpoint pemeriksaan kesehatan `/health`, captcha klik, cookie perangkat, pembatasan laju badan permintaan, CORS, resolusi IP asli, serta middleware log tautan.

Lihat [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) dan [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) untuk definisi antarmuka contoh, serta [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) untuk kode yang dihasilkan.

## Contoh penggunaan

Impor ke dalam `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Bangun layanan rute dan pasang ke server HTTP host:

```moonbit
// Bangun instansi layanan dengan penyimpanan captcha memori bawaan
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Atau teruskan secara eksplisit penyimpanan captcha kustom (misalnya @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Jalankan pengujian integrasi full-end untuk memverifikasi pemeriksaan kesehatan, captcha, RPC batch, pengiriman streaming, dan antarmuka deteksi:

```bash
moon test demo/app
```

## Deskripsi antarmuka

- `DEFAULT_BODY_LIMIT`: batas maksimum ukuran badan permintaan dalam byte secara default, ditetapkan tetap sebesar 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: membangun `@srv.Service` lengkap dengan penyimpanan captcha memori; jika nilai salt dengan panjang yang sah tidak disediakan, nilai akan dibuat secara acak
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: membangun layanan rute dengan backend penyimpanan apa pun yang mengimplementasikan `@captcha.Store`, lalu secara berurutan memasang pemeriksaan kesehatan, rute RPC yang dihasilkan, serta `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, dan `TraceLog`
- `reset_demo_state()`: mengatur ulang status penyimpanan to-do di memori untuk contoh (digunakan untuk isolasi pengujian)
