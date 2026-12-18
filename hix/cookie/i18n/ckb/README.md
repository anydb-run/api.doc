# hix/cookie

میدڵوێرێکی بێ‌دۆخی کوکیی ئامێر (ناوی بنەڕەتی `i`) بۆ دەرکردن، نوێکردنەوەی خۆکار و هەڵکێشانی ناسنامەی بەکارهێنەری ناهەماهەنگ.

هەر ناسنامەیەکی ئامێر لە 16 بایتی هەڕەمەکیی کریپتۆگرافیی و 3 بایتی ڕۆژانی دەرکردن کۆد دەکرێت بۆ زنجیرەی base64urlی 26 کاراکتەر؛ لە یەکەم سەرداندا کوکییەکی درێژخایەنی `HttpOnly` بە شێوەی خۆکار دەنێردرێت، دوای گەیشتن بە ماوەی نوێکردنەوە بە شێوەی خۆکار نوێ دەکرێتەوە، هەروەها پشتگیری لە بارکردنی دواخراوی IDی کاتی بەکارهێنەر بەپێی پێویستی دەکات.

ئەگەر پێویستە بە پشتبەستن بە لیستی پاشگرە گشتییەکان دامەنە تۆمارکراوەی eTLD+1 بە شێوەی خۆکار هەڵبکێشرێت بۆ هاوبەشکردنی کوکی لە نێوان ژێردامەنەکاندا، تکایە لەگەڵ [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl) بەکاربهێنە.

## نموونەی بەکارهێنان

لە `moon.pkg`دا هێنە ناوەوە:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

میدڵوێرەکە ڕێکبخەرە و لە فەنکشنی مامەڵەکردنی RPCدا ناسنامەی ئامێر و بەکارهێنەر هەڵبکێشە:

```moonbit
// دروستکردنی میدڵوێر بە کالباکی هەڵکێشانی ناسنامەی بەکارهێنەر
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // گەڕاندنەوەی 0UL واتای سەردانکەرە؛ بەهای جیاواز لە سفر واتای IDی بەکارهێنەری چالاکە
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// لە فەنکشنی مامەڵەکردنی RPCدا بەپێی پێویستی هەڵبکێشە (ئەنجامەکان لە هەمان بچەپدا بە شێوەی خۆکار کاش دەکرێن)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## ڕوونکردنەوەی ڕووکارەکان

### میدڵوێر و سیاسەتی دامەن

- `CookieI()`: میدڵوێری بنەڕەتیی کوکیی ئامێر دروست دەکات (ناوی `"i"`، تەنها بۆ دامەنی ئێستا، نوێکردنەوەی بنەڕەتیی 12 ڕۆژە)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: کالباکی هەڵکێشانی ناسنامەی بەکارهێنەری ناهەماهەنگ دروست و پەیوەست دەکات؛ دواترەکە هەروەها `@srv.Request` وەک هەڵگر وەردەگرێت
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: ناوی کوکی، سیاسەتی دامەن، تایبەتمەندیی `Secure` و متمانەکردن بە `X-Forwarded-Host` ڕێک دەخەن
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: ماوەی نوێکردنەوە و سەرچاوەی کات ڕێک دەخەن
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: بۆ نموونەیەکی هەبوو، هەڵکێشەری ناسنامەی بەکارهێنەری ناهەماهەنگ ڕێک دەخەن یان جێگۆڕکێی دەکەن
- `CookieI::wrap(next)`: جێبەجێکردنی `@srv.Layer`ە؛ ناسنامەی ئامێر و کالباکی هەڵکێشان دەخاتە ناو تایبەتمەندییەکانی داواکارییەوە و بەپێی پێویستی `Set-Cookie` دەنووسێت
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: سیاسەتەکانی `Domain`ی Host-Only، دامەنی جێگیر یان هەڵکێشانی داڕێژراو دیاری دەکەن

### هەڵکێشانی ناسنامە و جۆرە داتاکان

- `extract_device(ctx)`: `DeviceId`ی بچەپە ئێستاکە هەڵدەکێشێت؛ ئەگەر میدڵوێرەکە پەیوەست نەکرابێت، ناسنامەیەکی نوێ بە شێوەی کاتی دروست دەکات
- `extract_guest_uid(ctx)`: کالباکی هەڵکێشانی ڕێکخراو بانگ دەکات بۆ هەڵکێشانی `GuestUid` (بەبێ چالاکبوون بەهای `0`ە) و لەگەڵ `extract_uid`دا کاشی ناوبچەپ هاوبەش دەکات
- `extract_uid(ctx)`: `Uid`ی بەکارهێنەری چالاک هەڵدەکێشێت؛ ئەگەر ئەنجامی هەڵکێشان `0` بێت، هەڵەی دۆخی `NeedSignin` دەخاتەڕوو
- `DeviceId`: ڕێگەکانی `to_bytes()`، `to_base64()` (کلیلی ڕێڕەوی 22 کاراکتەر)، `is_new()` و `is_renewed()` پێشکەش دەکات
- `Uid` / `GuestUid`: جۆری پێچراوی ناسنامەی بەکارهێنەرە؛ بە `val()` ناسنامەی `UInt64` وەردەگیرێت
- `CookieError`: هەڵەی پشتڕاستکردنەوەی ڕێکخستنە؛ `BadDomain`، `BadName` و `message()` لەخۆ دەگرێت

### کۆدکردن و یارمەتیدەرەکانی نەگۆڕەکان

- `b64url_encode(data)` / `b64url_decode(str)`: کۆدکردن و کۆدشکێنانەوەی base64url بێ پڕکردنەوە
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: فەنکشنە یارمەتیدەرەکان بۆ یەکسانکردنی دامەن و پشکنینی ڕێکخستنی دەستووری
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: نەگۆڕەکانی ناوی بنەڕەتیی کوکی، ژمارەی بنەڕەتیی چرکەکانی نوێکردنەوە، ژمارەی بایتی ناسنامەی ئامێر و سنووری سەرەوەی ماوەی کاریگەری
