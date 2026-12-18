# demo/app

බහු-ඉලක්ක සම්පූර්ණ-ස්ටැක් උදාහරණ යෙදුමේ මූලික රවුටිං සවිකිරීමේ පැකේජය, Native සහ Cloudflare Workers ක්‍රියාකාරිත්වයන් සඳහා සහාය දක්වයි.

කේත ජනකයෙන් නිපදවන `/todo` සහ `/probe` RPC සේවා, `/health` සෞඛ්‍ය පරීක්ෂණ එන්ඩ්පොයින්ට්, ක්ලික් කැප්චා, උපාංග Cookie, ඉල්ලීම් පිටපත් සීමාකිරීම, CORS, සැබෑ IP විශ්ලේෂණය සහ ගමන් මාර්ග ලොග් මැදිස්ථාන ඒකාබද්ධ කරයි.

උදාහරණ අතුරුමුහුණත් නිර්වචන [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) සහ [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) හි දැක්වේ; ජනිත කේතය [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) හි ඇත.

## භාවිත උදාහරණය

`moon.pkg` තුළ ආයාත කරන්න:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

රවුටිං සේවාව ගොඩනඟා සත්කාරක HTTP සර්වරයට සවි කරන්න:

```moonbit
// පෙරනිමි මතක කැප්චා ගබඩාව භාවිතයෙන් සේවා අවස්ථාව ගොඩනඟන්න
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// නැතහොත් අභිරුචි කැප්චා ගබඩාවක් පැහැදිලිව ලබා දෙන්න (උදා: @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

සම්පූර්ණ-අන්ත ඒකාබද්ධ පරීක්ෂණ ක්‍රියාත්මක කර සෞඛ්‍ය පරීක්ෂණය, කැප්චා, කාණ්ඩ RPC, ප්‍රවාහන තල්ලු කිරීම සහ පරීක්ෂණ අතුරුමුහුණත් සත්‍යාපනය කරන්න:

```bash
moon test demo/app
```

## අතුරුමුහුණත් විස්තරය

- `DEFAULT_BODY_LIMIT`: පෙරනිමි ඉල්ලීම් පිටපත් බයිට් ඉහළ සීමාව, 1 MiB ලෙස ස්ථිරයි
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: මතක කැප්චා ගබඩාව භාවිතයෙන් සම්පූර්ණ `@srv.Service` එකක් ගොඩනඟයි; වලංගු දිගකින් යුත් සෝල්ට් අගයක් ලබා නොදුන් විට ස්වයංක්‍රීයව අහඹු ලෙස ජනනය කරයි
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: `@captcha.Store` ක්‍රියාත්මක කරන ඕනෑම ගබඩා පසුබිමක් භාවිතයෙන් රවුටිං සේවාව ගොඩනඟයි; පිළිවෙළින් සෞඛ්‍ය පරීක්ෂණය, ජනිත RPC රවුටි සහ `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog` සවි කරයි
- `reset_demo_state()`: උදාහරණයේ මතකයේ ඇති කළ යුතු කාර්ය ගබඩා තත්ත්වය නැවත පිහිටුවයි (පරීක්ෂණ හුදකලා කිරීම සඳහා)
