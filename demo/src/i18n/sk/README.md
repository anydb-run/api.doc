# demo/app

Jadrový balík na zostavenie routingu pre multiplatformovú full-stack ukážkovú aplikáciu, podporujúci spustenie v prostredí Native aj Cloudflare Workers.

Integruje služby RPC `/todo` a `/probe` vygenerované generátorom kódu, koncový bod kontroly stavu `/health`, overovanie kliknutím, zariadeniové súbory cookie, obmedzenie veľkosti tela požiadavky, CORS, rozlišovanie skutočnej IP adresa a middleware pre logovanie prepojení.

Definície ukážkových rozhraní nájdete v [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) a [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), generovaný kód v [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Príklad použitia

Pridajte do `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Vytvorte routovaciu službu a pripojte ju k hostiteľskému HTTP serveru:

```moonbit
// Vytvorte inštanciu služby s predvoleným uložením overovacích kódov v pamäti
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// alebo explicitne prejdite vlastné úložisko overovacích kódov (napríklad @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Spustite integračný test celého riešenia a overte kontrolu stavu, overovacie kódy, hromadné RPC, streamové zasielanie a detekčné rozhranie:

```bash
moon test demo/app
```

## Popis rozhraní

- `DEFAULT_BODY_LIMIT`: predvolený horný limit veľkosti tela požiadavky v bajtoch, pevne nastavený na 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: vytvorí kompletný `@srv.Service` s uložením overovacích kódov v pamäti; ak nie je poskytnutý soľný reťazec správnej dĺžky, automaticky sa vygeneruje náhodný
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: vytvorí routovaciu službu s ľubovoľným úložiskom implementujúcim `@captcha.Store` a postupne pripojí kontrolu stavu, vygenerované routy RPC a middleware `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog`
- `reset_demo_state()`: vynuluje stav úložiska úloh v pamäti používaného v ukážke (na izoláciu testov)
