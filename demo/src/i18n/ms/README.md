# demo/app

Pakej pemasangan laluan teras untuk aplikasi contoh full-stack rentas sasaran, menyokong pelaksanaan Native dan Cloudflare Workers.

Menyepadukan perkhidmatan RPC `/todo` dan `/probe` yang dijana oleh penjana kod, titik akhir pemeriksaan kesihatan `/health`, CAPTCHA klik, kuki peranti, pengehadan kadar badan permintaan, CORS, penghuraian IP sebenar, dan perisian tegak log pautan.

Lihat [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) dan [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) untuk definisi antara muka contoh, dan [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) untuk kod yang dijana.

## Contoh penggunaan

Import dalam `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Bina perkhidmatan laluan dan pasangkannya pada pelayan HTTP hos:

```moonbit
// Bina instans perkhidmatan menggunakan storan CAPTCHA memori lalai
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Atau hantar secara eksplisit storan CAPTCHA tersuai (contohnya @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Jalankan ujian bersepadu penuh untuk mengesahkan pemeriksaan kesihatan, CAPTCHA, RPC berkelompok, penstriman dan antara muka prob:

```bash
moon test demo/app
```

## Penerangan antara muka

- `DEFAULT_BODY_LIMIT`: had maksimum bait badan permintaan lalai, ditetapkan pada 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: membina `@srv.Service` lengkap menggunakan storan CAPTCHA memori; jika nilai garam dengan panjang yang sah tidak disediakan, ia akan dijana secara rawak secara automatik
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: membina perkhidmatan laluan menggunakan mana-mana backend storan yang melaksanakan `@captcha.Store`, kemudian memasang pemeriksaan kesihatan, laluan RPC yang dijana, serta `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, dan `TraceLog` secara berturutan
- `reset_demo_state()`: menetapkan semula keadaan storan senarai tugasan dalam memori untuk contoh (digunakan untuk pengasingan ujian)
