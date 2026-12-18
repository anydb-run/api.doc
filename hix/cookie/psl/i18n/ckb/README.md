# hix/cookie/psl

شیکردنەوەی ناوی دامەنەی تۆمارکراو و فراوانکردنی سیاسەتی ناوی دامەنەی Cookie لەسەر بنەمای لیستی پاشگرە گشتییەکان.

بە پشتبەستن بە کتێبخانەی ڕێسای ناوخۆیی، پاشگرە گشتییە چەندپلەکان لاببرێ و پۆرت و کاراکتەرە نایاساییەکان پشتڕاست بکاتەوە، بۆ [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) سیاسەتی `CookieDomain` دابین بکات کە بە شێوەی خۆکار Cookie لە نێوان ژێردامەنەکان هاوبەش بکات.

## نموونەی بەکارهێنان

لە `moon.pkg` دا هێنە ناوەوە:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

بە شێوەی خۆکار ناوی دامەنەی تۆمارکراوی داواکارییەکە دەرهێنە و Cookieی ئامێرەکە هاوبەش بکە:

```moonbit
// بە شێوەی خۆکار Cookie Domainی api.example.com.cn دەکاتە example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// ناوی دامەنەی تۆمارکراو بە جیا شیکارەوە و پشتڕاستی بکەرەوە
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## ڕوونکردنەوەی ڕووکار

- `auto_tld()`：سیاسەتی `@cookie.CookieDomain` دەگەڕێنێتەوە کە eTLD+1ی ناوی دامەنەی تۆمارکراو بە شێوەی دینامیکی و بەپێی ناوی دامەنەی داواکارییەکە هەژمار دەکات؛ لە کاتی ڕووبەڕووبوونەوە لەگەڵ دامەنەی تاک‌تێگ، IP یان پاشگری گشتیی خاو، دەگەڕێتەوە بۆ Host-Only
- `fixed(domain)`：پشتڕاست دەکاتەوە کە هەڵبژاردەکە ناوی دامەنەیەکی تۆمارکراوی یاسایی و نایپاشگری گشتییە؛ ئەگەر پشتڕاست بووەوە، `@cookie.CookieDomain`ێکی جێگیر دروست دەکات، ئەگەرنا `@cookie.CookieError::BadDomain` دەخاتەڕوو
- `registrable_domain(host)`：eTLD+1ی هاوتای ناوی میوانی ستانداردکراو (لەبەرگرتنەوەی پۆرت، خاڵی کۆتایی و گۆڕین بۆ پیتی بچووک) شیکارەوە؛ ئەگەر هەڵبژاردەکە IP، localhost، پاشگری گشتیی خاو یان بە شێوەی ڕێزمانی نایاسایی بێت، `None` دەگەڕێنێتەوە
