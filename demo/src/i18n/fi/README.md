# demo/app

Monitavoitteisen full-stack-esimerkkisovelluksen ydinsääntöjen kokoonpanupaketti, joka tukee Native- ja Cloudflare Workers -ajoympäristöjä.

Yhdistää koodigeneraattorin tuottamat `/todo`- ja `/probe`-RPC-palvelut, terveyden tarkistuspäätepisteen `/health`, CAPTCHA-tarkistuksen, laiteväreisen, pyyntöruumiin rajauksen, CORS:n, todellisen IP-osoitteen tunnistamisen ja ketjupäivätyksen välitysohjelmiston.

Esimerkkirajapintojen määritelmät: [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) ja [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), generoitu koodi: [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Käyttöesimerkki

Tuodaan tiedostoon `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Luodaan reitityspalvelu ja liitetään se isäntäsovelluksen HTTP-palvelimeen:

```moonbit
// Luo palveluinstanssi oletusarvoisesti muistissa toimivalla CAPTCHA-tallennuksella
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// tai välitetään eksplisiittisesti mukautettu CAPTCHA-tallennus (esim. @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Suoritetaan monitahoiset integraatiotestit terveyden tarkistuksen, CAPTCHA:n, erä-RPC:n, suoratoistolähetysten ja testirajapintojen varmistamiseksi:

```bash
moon test demo/app
```

## Rajapintojen kuvaus

- `DEFAULT_BODY_LIMIT`: Pyyntöruumiin oletusarvoinen tavumääräraja, kiinteästi 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: Luo muistissa toimivalle CAPTCHA-tallennukselle perustuvan täydellisen `@srv.Service`-instanssin; jos suolan pituus on virheellinen, se generoidaan satunnaisesti automaattisesti
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: Luo reitityspalvelun millä tahansa `@captcha.Store`-rajapintaa toteuttavalla tallennusbackendilla. Liittää järjestyksessä terveydentilan tarkistuksen, generoidut RPC-reitit sekä välitysohjelmistot `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog`
- `reset_demo_state()`: Nollaa esimerkin muistissa olevan tehtäväluettelon tila (testien eristämiseen)
