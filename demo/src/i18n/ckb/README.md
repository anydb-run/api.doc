# demo/app

پەکی ڕێکخستنی ڕوتی سەرەکی ئەپلیکەیشنی نموونەیی هەموو-ستەک بۆ ئامانجە جیاوازەکان، کە پشتگیری لە جێبەجێکردن بە Native و Cloudflare Workers دەکات.

خزمەتگوزارییە RPCـەکانی `/todo` و `/probe` کە بەرهەمی گێنەری کۆدن، ئەندپۆینتی پشکنینی تەندروستیی `/health`، ڤێریفایکردنی کلیک، Cookieـی ئامێر، سنووردارکردنی ڕێژەی بادی داواکاری، CORS، شیکردنەوەی IPـی ڕاستەقینە و میدڵوێری تۆمارکردنی زنجیرەی پەیوەندی یەک دەخاتەوە.

پێناسەی ڕووکارە نموونەییەکان لە [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) و [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) ببینە؛ کۆدی بەرهەمهێنراو لە [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) ـە.

## نموونەی بەکارهێنان

لە `moon.pkg` ـدا هێنە ناوەوە:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

خزمەتگوزاریی ڕوت دروست بکە و بە سێرڤەری HTTPـی خانەخوێ ببەستەوە:

```moonbit
// بە هەڵگرتنی ڤێریفایکردن لە بیرگەی ناوخۆیی و بە شێوەی بنەڕەتی، نموونەیەکی خزمەتگوزاری دروست بکە
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// یان بە شێوەی ئاشکرا هەڵگرتنی ڤێریفایکردنی خۆساز بنێرە (بۆ نموونە @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

تاقیکردنەوەی یەکگرتووی هەموو لایەکان جێبەجێ بکە بۆ پشتڕاستکردنەوەی پشکنینی تەندروستی، ڤێریفایکردن، RPCـی کۆمەڵەیی، ناردنی ڕەوتی و ڕووکاری پشکنین:

```bash
moon test demo/app
```

## ڕوونکردنەوەی ڕووکارەکان

- `DEFAULT_BODY_LIMIT`: زۆرترین سنووری باجۆری بادی داواکاری بە شێوەی بنەڕەتی، کە بە جێگیری 1 MiB ـە
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: بە بەکارهێنانی هەڵگرتنی ڤێریفایکردن لە بیرگەی ناوخۆیی، `@srv.Service`ـێکی تەواو دروست دەکات؛ ئەگەر بەهای saltـی دروست نەدرێت، بە شێوەی خۆکار بەهایەکی هەڕەمەکی دروست دەکات
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: بە بەکارهێنانی هەر جۆرە پشتبنەمایەکی هەڵگرتن کە `@captcha.Store` جێبەجێ دەکات، خزمەتگوزاریی ڕوت دروست دەکات و بە ڕیز ئەندپۆینتی پشکنینی تەندروستی، ڕوتە RPCـە بەرهەمهێنراوەکان و `CaptchaLayer`، `CookieI`، `BodyLimit`، `Cors`، `RealIp` و `TraceLog` پێکەوە دەبەستێتەوە
- `reset_demo_state()`: دۆخی هەڵگرتنی کارەکانی تەواونەکراو لە بیرگەی ناوخۆیی نموونەکە دەگەڕێنێتەوە بۆ دۆخی سەرەتا (بۆ جیاکردنەوەی تاقیکردنەوەکان بەکاردێت)
