# demo/app

Galvenais maršrutēšanas komplekts universālai pilna steka piemērojumprogrammai, kas atbalsta darbību gan Native, gan Cloudflare Workers vidē.

Apvieno kodu ģeneratora izveidotos `/todo` un `/probe` RPC pakalpojumus, veselības pārbaudes galapunktu `/health`, klikšķa CAPTCHA, ierīču sīkfailus, pieprasījuma ķermeņa ierobežošanu, CORS, reālā IP noteikšanu un tīkla žurnāla starpniekprogrammas.

Piemēra saskarņu definīcijas skatāmas [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) un [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), ģenerētais kods — [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Lietošanas piemērs

Iekļaujiet `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Izveidojiet maršrutēšanas pakalpojumu un piesaistiet to saimnieka HTTP serverim:

```moonbit
// Izveidojiet pakalpojuma instanci, izmantojot noklusējuma atmiņas CAPTCHA glabātāju
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// vai tieši norādiet pielāgotu CAPTCHA glabātāju (piem., @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Palaist visa steka integrācijas testus, lai pārbaudītu veselības pārbaudi, CAPTCHA, masveida RPC, straumēšanas un zondēšanas saskarnes:

```bash
moon test demo/app
```

## Saskarņu apraksts

- `DEFAULT_BODY_LIMIT`: noklusējuma maksimālais pieprasījuma ķermeņa apjoms baitos, fiksēts 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: izveido pilnu `@srv.Service`, izmantojot atmiņā glabātu CAPTCHA; ja netiek norādīts derīga garuma sāls, tas tiek automātiski ģenerēts nejauši
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: izveido maršrutēšanas pakalpojumu, izmantojot jebkuru `@captcha.Store` īstenojošu glabātavas aizmuguri, un secīgi piesaista veselības pārbaudi, ģenerētos RPC maršrutus, kā arī `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp` un `TraceLog`
- `reset_demo_state()`: atiestata piemēra atmiņas uzdevumu saraksta stāvokli (testu izolēšanai)
