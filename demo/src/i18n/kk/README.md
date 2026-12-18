# demo/app

Көп мақсатты толық стек мысалдық қосымшаның негізгі жолдау құрастыру пакеті, Native және Cloudflare Workers ортасында орындалуды қолдайды.

Код генераторынан түзілген `/todo` мен `/probe` RPC қызметтерін, `/health` денсаулық тексеру түйінін, тығу каптшасын, құрылғы Cookie-ін, сұрау денесінің ағын шектеуін, CORS, нақты IP шешуі мен ізім жүйе-күнделігі орта қабаттарын біріктіреді.

Мысалдық интерфейс анықтамалары [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) мен [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) сипаттамаларында, генерацияланған код [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) қарпында көрсетілген.

## Қолдану мысалы

`moon.pkg` іріні кірістіру:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Жолдау қызметін құрып, қожай HTTP серверіне орналастыру:

```moonbit
// Негізгі жәдімдемесіндегі каптша сақтау құрылғысымен қызмет инстансын құру
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Немесе нақты каптша сақтау құрылғысын айқындап беру (мысалы, @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Барлық бет бойынша интеграциялық тесті орындап, денсаулық тексеруді, каптшаны, топтық RPC-ны, ағын тарауды және зондау интерфейстерін растау:

```bash
moon test demo/app
```

## Интерфейс сипаттамасы

- `DEFAULT_BODY_LIMIT`: негізгі сұрау денесінің байт шегі, тұрақты 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: жәдімдемесіндегі каптша сақтау құрылғысымен толық `@srv.Service` құрады, жарамды ұзындықтағы тұз мәні берілмесе автоматты түрде кездейсоқ генерациялайды
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: `@captcha.Store`-ді іске асыратын кез келген сақтау бәйінімен жолдау қызметін құрады, ретімен денсаулық тексеруді, генерацияланған жолдау маршруттарын және `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog` орта қабаттарын орнатады
- `reset_demo_state()`: мысалдық жәдімдемесіндегі нұсқа тапсырма сақтау құрылғысының жағдайын нөлдейді (тест оқшаулау үшін)
