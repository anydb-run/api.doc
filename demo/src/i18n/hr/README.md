# demo/app

Glavni paket za sastavljanje rutiranja temeljne primjerke višestacke aplikacije, podržava izvršavanje u Native i Cloudflare Workers okruženjima.

Integrira RPC usluge `/todo` i `/probe` generirane generatorom koda, krajnju točku provjere ispravnosti `/health`, klik provjeru ispravnosti, cookie-e uređaja, ograničavanje veličine tijela zahtjeva, CORS, razrješavanje stvarne IP adrese i middleware za logiranje lanca.

Primjer definicije sučelja pogledajte u [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) i [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), generirani kod u [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Primjer uporabe

Uvedite u `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Izgradite rutirnu uslugu i pričvrstite je na domaći HTTP poslužitelj:

```moonbit
// Izgradite instancu usluge pomoću zadane pohrane provjera ispravnosti u memoriji
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// ili eksplicitno proslijedite prilagođenu pohranu provjera ispravnosti (npr. @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Pokrenite integrirano testiranje svih krajeva radi provjere ispravnosti, provjere ispravnosti klikom, grupnih RPC poziva, strujnog slanja i sučelja za ispitivanje:

```bash
moon test demo/app
```

## Opis sučelja

- `DEFAULT_BODY_LIMIT`: zadani gornji prag veličine tijela zahtjeva u bajtovima, fiksno postavljen na 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: izgrađuje potpuni `@srv.Service` pomoću pohrane provjera ispravnosti u memoriji; ako nije navedena vrijednost soli odgovarajuće duljine, automatski se generira nasumična
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: izgrađuje rutirnu uslugu pomoću bilo kojeg pozadinskog sustava za pohranu koji implementira `@captcha.Store`, a zatim redom pričvršćuje provjeru ispravnosti, generirane RPC rute te `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog`
- `reset_demo_state()`: poništava stanje pohrane zadataka u memoriji primjerke (za izolaciju testiranja)
