# demo/app

Kross-objektli to'liq stek namunaviy ilova uchun asosiy routing jamlanmasi; Native va Cloudflare Workers muhitlarida ishlashni qo'llab-quvvatlaydi.

Kod generatori hosil qilgan `/todo` va `/probe` RPC xizmatlari, sog'liqni tekshirish `/health` nuqtasi, tasma kodini kirish, qurilma Cookie, so'rov tanasini cheklash, CORS, haqiqiy IP manzilni aniqlash va trassirovka jurnalari o'rta dasturlarini birlashtiradi.

Namunaviy interfeys ta'riflari [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) va [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) da, generatsiya qilingan kod esa [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) da keltirilgan.

## Ishlatish misoli

`moon.pkg` da kiriting:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Routing xizmatini yaratib, mezbon HTTP serveriga biriktiring:

```moonbit
// Xizmat nushasini standart xotira tasdiqlash kodlarini saqlash vositasi bilan yarating
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Yoki tasdiqlash kodlarini saqlash uchun o'zlashtirilgan vositani aniq uzating (masalan, @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

To'liq integratsion sinov orqali sog'liqni tekshirish, tasdiqlash kodi, ommaviy RPC, oqimli uzatish va tekshiruv interfeyslarini tasdiqlang:

```bash
moon test demo/app
```

## Interfeyslar sharhi

- `DEFAULT_BODY_LIMIT`: so'rov tanasining standart bayt cheklovi, doimiy 1 MiB ga teng
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: xotira tasdiqlash kodlarini saqlash vositasi bilan to'liq `@srv.Service` yaratadi; qonuniy uzunlikdagi tuzatish taqdim etilmasa, uni avtomatik tasodifiylashtiradi
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: `@captcha.Store` interfeysini amalga oshiruvchi istalgan saqlash orqali routing xizmatini yaratadi va navbatma-navbat sog'liqni tekshirish, generatsiya qilingan RPC routerlari hamda `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog` o'rta dasturlarini biriktiradi
- `reset_demo_state()`: namunaviy xotiradagi bajarilishi kerak vazifalarni saqlash holatini tiklaydi (testlar izolyatsiyasi uchun)
