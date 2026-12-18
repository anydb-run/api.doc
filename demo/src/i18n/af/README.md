# demo/app

Die kernroete-aanpassingspakket van die kruisdoel, volle-stapel-voorbeeldtoepassing, wat Native- en Cloudflare Workers-afrigting ondersteun.

Integreer die `/todo`- en `/probe`-RPC-dienste wat deur die kodegenerator gegenereer is, die gesondheidskontrole-eindpunt `/health`, klik-verifikasiekodes, toestelkoekies, versoekliggaam-beperking, CORS, werklike-IP-ontleding en kettinglogboek-middelware.

Sien die voorbeeldkoppelvlakdefinisies by [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) en [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), en die gegenereerde kode by [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Gebruiksvoorbeeld

Voer dit in `moon.pkg` in:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Bou die roetediens en koppel dit aan die gasheer-HTTP-bedieners:

```moonbit
// Bou die diensinstansie met die verstekgeheue-verifikasiekode-berging
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// of verskaf eksplisiet 'n pasgemaakte verifikasiekode-berging (byvoorbeeld @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Voer die volledige integrasietoetse uit om gesondheidskontroles, verifikasiekodes, massale RPC, stroomstuur en die opsporingskoppelvlak te verifieer:

```bash
moon test demo/app
```

## Koppelvlakbeskrywing

- `DEFAULT_BODY_LIMIT`: die verstek maksimum versoekliggaamgrootte in grepe, vasgestel op 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: bou 'n volledige `@srv.Service` met geheue-verifikasiekode-berging; indien geen geldige lengte-sout verskaf word nie, word dit outomaties met 'n ewekansige waarde gegenereer
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: bou die roetediens met enige opslag-agterkant wat `@captcha.Store` implementeer, en koppel daarnaastens die gesondheidskontrole, die gegenereerde RPC-roetes, `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp` en `TraceLog`
- `reset_demo_state()`: herstel die voorbeeld-toestand van die taaklys-berging in geheue (vir toetsisolering)
