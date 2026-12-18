# demo/app

Kjarnapakki leiðsölnarheildarforritsins, styður Native og Cloudflare Workers.

Sameinar `/todo`- og `/probe`-RPC-þjónustu úr kóðagerðarbúnaði, heilsukannslustöðina `/health`, smelluvottorð, tækja-Cookie, takmörkun á beiðnir, CORS, raunverulega IP-greiningu og tengslaskráningarmillihluta.

Sjá [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) og [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) fyrir dæmigerða viðmótsskilgreiningu og [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) fyrir kóðann sem er búið til.

## Notkunaratriði

Taktu þetta inn í `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Búðu til leiðsöluþjónustu og festu hana við HTTP-þjón hýslisins:

```moonbit
// Búðu til þjónustudæmi með sjálfgefnum minnisgeymslu fyrir vottorð
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Eða sendu inn sérstaka vottorðageymslu (til dæmis @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Keyrðu heildarþróaða prófun til að sannreyna heilsukönnun, vottorð, hóp-RPC, streymingu og könnunarviðmót:

```bash
moon test demo/app
```

## Viðmótsskýringar

- `DEFAULT_BODY_LIMIT`: Sjálfgefin hámarksstærð beiðnir í bytes, fastur 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: Býr til heildar `@srv.Service` með minnisgeymslu fyrir vottorð; ef ekki er gefin upp gild lengd á salti er hún búin til af handahófi.
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: Býr til leiðsöluþjónustu með hvaða útfærslu sem er af `@captcha.Store` og festir í röð heilsukönnun, RPC-leiðir sem búið er til, auk `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp` og `TraceLog`.
- `reset_demo_state()`: Endurstillir stöðu minnisgeymslunnar fyrir verkefnalista í dæminu (notað til aðskilnaðar prófana).
