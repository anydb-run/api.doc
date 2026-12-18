# demo/app

Osrednji paket za sestavljanje poti v celoviti aplikaciji, ki deluje na več ciljnih platformah ter podpira izvajanje v Native okolju in Cloudflare Workersih.

Integrira storitvi RPC `/todo` in `/probe`, ki jih ustvari generator kode, končno točko za preverjanje stanja `/health`, CAPTCHA, piškotke za naprave, omejevanje velikosti zahtevkov, CORS, razčlenjevanje dejanskega IP-ja ter vmesnike za beleženje sledi povezav.

Opredelitev zgornjih vmesnikov je na voljo v [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) in [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), ustvarjena koda pa v [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Primer uporabe

Vnesite v `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Izgradite storitev poti in jo povežite z gostujočim strežnikom HTTP:

```moonbit
// Za ustvarjanje instance storitve uporabite privzeto pomnilniško shrambo za CAPTCHA
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// ali pa eksplicitno podajte lastno shrambo za CAPTCHA (na primer @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Izvedite celovite integracijske teste za preverjanje stanja, CAPTCHA, množičnih klicev RPC, pretočnih sporočil in vmesnika za zaznavanje:

```bash
moon test demo/app
```

## Opis vmesnikov

- `DEFAULT_BODY_LIMIT`: privzeta zgornja meja velikosti zahtevka v bajtih, fiksno nastavljena na 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: z uporabo pomnilniške shrambe za CAPTCHA ustvari celoten `@srv.Service`; če ni podan sol z ustrezno dolžino, ga samodejno ustvari naključno
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: z uporabo poljubnega zalednega skladišča, ki implementira `@captcha.Store`, ustvari storitev poti ter nanjo zaporedoma poveže preverjanje stanja, ustvarjene poti RPC in vmesnike `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp` ter `TraceLog`
- `reset_demo_state()`: ponastavi stanje pomnilniške shrambe opravkov v zgornjem primeru (za izolacijo testov)
