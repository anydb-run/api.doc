# demo/app

Бастаи асосии ҷамъоварии роҳҳо барои барномаи намунавии пурраи стек барои ҳадафҳои гуногун, ки коркарди Native ва Cloudflare Workers-ро дастгирӣ мекунад.

Хидматҳои RPC-и `/todo` ва `/probe`-ро, ки аз тавлидкунандаи код ба вуҷуд омадаанд, нуктаи санҷиши саломатии `/health`, каптчa-и кликӣ, Cookie-и дастгоҳ, маҳдудсозии ҳаҷми бадани дархост, CORS, таҳлили IP-и воқеӣ ва васситҳои сабти пайвастро муттаҳид мекунад.

Таърифи интерфейсҳои намунавиро дар [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) ва [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), коди тавлидшударо дар [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) бинед.

## Мисоли истифода

Дар `moon.pkg` ворид кунед:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Хидмати роҳсозиро сохта, ба сервери HTTP-и мизбон пайваст кунед:

```moonbit
// Бо истифода аз захираи пешфарзии хотирӣ барои каптчa нусхаи хидматро созед
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Ё захираи фармоишии каптчa-ро ба таври ошкоро гузаронед (масалан, @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Санҷиши якҷояи тамоми тарафҳоро иҷро карда, санҷиши саломатӣ, каптчa, RPC-и дастаҷамъона, пахши ҷараёнӣ ва интерфейси санҷиширо тасдиқ кунед:

```bash
moon test demo/app
```

## Шарҳи интерфейсҳо

- `DEFAULT_BODY_LIMIT`: ҳадди аксари пешфарзии байтҳои бадани дархост, ки ба 1 MiB муқаррар шудааст
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: бо истифода аз захираи хотирӣ барои каптчa `@srv.Service`-и пурра месозад; агар солиди дарозии мувофиқ пешниҳод нашавад, он ба таври тасодуфӣ тавлид мешавад
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: бо истифода аз ҳар гуна бекэнди захиракунандае, ки `@captcha.Store`-ро амалӣ мекунад, хидмати роҳсозиро месозад ва пайдарпай санҷиши саломатӣ, роҳҳои RPC-и тавлидшуда, инчунин `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp` ва `TraceLog`-ро пайваст мекунад
- `reset_demo_state()`: ҳолати захираи рӯйхати корҳои намунавиро дар хотира барқарор мекунад (барои ҷудо кардани санҷишҳо)
