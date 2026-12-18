# demo/app

مۇشۇنۇملىق نىشانلار ئۈچۈن پۈتكۈل يىلتىز مىسال قۇرۇلۇمىنىڭ ئاساسىي يوللاش توپلىنىش پاكېتى، Native ۋە Cloudflare Workers ئىجرا مۇھىتىنى قوللايدۇ.

كود ھاسىللىغۇچىسىنىڭ ھاسىل قىلغان `/todo` ۋە `/probe` RPC مۇلازىمەتلىرىنى، سەھىيە تەكشۈرۈش ئۇچى `/health` نى، چېكىش تۇردۇق كودىنى، ئۈسكۈنە Cookie سىنى، ئىلتىماس بەدەن سىجىللىقى چەكلىمىسىنى، CORS نى، ھەقىقىي IP تەھلىلىنى ۋە باغلىنىش خاتىرىسى ئوتتۇرا ۋاسىتىلىرىنى بىرلەشتۈرىدۇ.

مىسال ئارايۈز بەلگىلىمىلىرىنى [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) ۋە [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) دىن، ھاسىل قىلىنغان كودنى [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) دىن كۆرۈڭ.

## ئىشلىتىش مىسالى

`moon.pkg` ئىچىگە كىرگۈزۈڭ:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

يوللاش مۇلازىمىتىنى قۇرۇپ، ئۇنى ئاساسىي HTTP مۇلازىمىتىگە ئاسىڭىز:

```moonbit
// كۆڭۈلدىكى كود ساقلىغۇچنى ئىشلىتىپ مۇلازىمەت نۇسخىسىنى قۇرۇش
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// ياكى ئۆزلىك قۇرۇلغان كود ساقلىغۇچنى ئېنىق كىرگۈزۈش (مەسىلەن @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

پۈتكۈل تەرەپ بىرلەشمە سىناقنى يۈرگۈزۈپ، سەھىيە تەكشۈرۈش، تۇردۇق كودى، توپلاملىق RPC، ئېقىملىق يوللاش ۋە سىناق ئارايۈزىنى دەلىللەڭ:

```bash
moon test demo/app
```

## ئارايۈز چۈشەندۈرۈشى

- `DEFAULT_BODY_LIMIT` : كۆڭۈلدىكى ئىلتىماس بەدەنى بايت چەك قىممىتى، مۇقىم 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)` : كود ساقلىغۇچنى ئىشلىتىپ تولۇق `@srv.Service` قۇرىدۇ؛ قانۇنلۇق ئۇزۇنلۇقتىكى تۇز قىممىتى تەمىنلەنمىسە، ئاپتوماتىك ھالدا تاسادىپىي ھاسىل قىلىدۇ
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)` : ھەر قانداق `@captcha.Store` ئەمەلگە ئاشۇرۇلغان ساقلاش ئارقا تەرەپىنى ئىشلىتىپ يوللاش مۇلازىمىتى قۇرىدۇ؛ سەھىيە تەكشۈرۈش، ھاسىل قىلىنغان RPC يوللىرى ۋە `CaptchaLayer`، `CookieI`، `BodyLimit`، `Cors`، `RealIp`، `TraceLog` نى تەرتىپ بويىچە ئاسىدۇ
- `reset_demo_state()` : مىسالدىكى ئىشلار تىزىملىكى ساقلىغۇچ ھالىتىنى قايتا تازىلايدۇ (سىناق ئايرىلىشى ئۈچۈن)
