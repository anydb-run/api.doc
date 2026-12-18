# demo/app

Pachetul central de asamblare a rutelor pentru aplicația de exemplu full-stack multi-țintă, care suportă rularea atât pe Native, cât și pe Cloudflare Workers.

Integrează serviciile RPC `/todo` și `/probe` generate de generatorul de cod, endpoint-ul de verificare a stării `/health`, codul de verificare prin clic, cookie-urile de dispozitiv, limitarea dimensiunii corpului cererii, CORS, rezolvarea IP-ului real și middleware-ul de jurnalizare a lanțului de apeluri.

Definițiile de exemplu ale interfețelor se găsesc în [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) și [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), iar codul generat se află în [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Exemplu de utilizare

Importați în `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Construiți serviciul de rutare și montați-l pe serverul HTTP gazdă:

```moonbit
// Construiește instanța serviciului folosind stocarea implicită a codurilor de verificare în memorie
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// sau transmiteți explicit o stocare personalizată a codurilor de verificare (de exemplu @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Rulați testele de integrare pentru toate capetele pentru a verifica verificarea stării, codurile de verificare, RPC-ul în lot, push-ul în flux și interfața de detecție:

```bash
moon test demo/app
```

## Descrierea interfețelor

- `DEFAULT_BODY_LIMIT`: limita implicită a dimensiunii corpului cererii în octeți, fixată la 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: construiește un `@srv.Service` complet folosind stocarea în memorie a codurilor de verificare; dacă nu este furnizată o valoare de salt de lungime validă, aceasta este generată aleatoriu
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: construiește serviciul de rutare folosind orice backend de stocare care implementează `@captcha.Store`, montând succesiv verificarea stării, rutele RPC generate, precum și `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp` și `TraceLog`
- `reset_demo_state()`: resetează starea stocării listei de sarcini din exemplul de test din memorie (folosită pentru izolarea testelor)
