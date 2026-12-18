# hix/cookie/psl

সাধারণ সাফিক্স তালিকাভিত্তিক নিবন্ধযোগ্য ডোমেইন রেজোলিউশন এবং কুকি ডোমেইন নীতি সম্প্রসারণ।

অন্তর্নিহিত নিয়মভিত্তিক লাইব্রেরির সাহায্যে একাধিক-স্তরের সাধারণ সাফিক্স অপসারণ এবং পোর্ট ও অবৈধ অক্ষর যাচাই করে, [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie)-এর জন্য উপ-ডোমেইনজুড়ে কুকি স্বয়ংক্রিয়ভাবে শেয়ার করার `CookieDomain` নীতি প্রদান করে।

## ব্যবহারের উদাহরণ

`moon.pkg`-এ অন্তর্ভুক্ত করুন:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

অনুরোধের নিবন্ধযোগ্য ডোমেইন স্বয়ংক্রিয়ভাবে নির্ণয় করে ডিভাইসের কুকি শেয়ার করুন:

```moonbit
// api.example.com.cn-এর Cookie Domain স্বয়ংক্রিয়ভাবে example.com.cn-এ সেট করবে
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// নিবন্ধযোগ্য ডোমেইন আলাদাভাবে রেজোলিউশন ও যাচাই করবে
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## ইন্টারফেস বিবরণ

- `auto_tld()`: অনুরোধের ডোমেইন অনুযায়ী নিবন্ধযোগ্য ডোমেইন eTLD+1 গণনা করে `@cookie.CookieDomain` নীতি ফেরত দেয়; একক-ট্যাগ ডোমেইন, আইপি বা শুধু সাধারণ সাফিক্স পাওয়া গেলে Host-Only-এ ফিরে যায়
- `fixed(domain)`: ইনপুটটি বৈধ এবং সাধারণ সাফিক্স নয় এমন নিবন্ধযোগ্য ডোমেইন কি না যাচাই করে; যাচাই পাস করলে একটি স্থির `@cookie.CookieDomain` তৈরি করে, অন্যথায় `@cookie.CookieError::BadDomain` প্রকাশ করে
- `registrable_domain(host)`: মানকীকৃত হোস্টনেম (পোর্ট, শেষের ডট অপসারণ এবং ছোট অক্ষরে রূপান্তরের পর) অনুরূপ eTLD+1 রেজোলিউশন করে; ইনপুটটি আইপি, localhost, শুধু সাধারণ সাফিক্স বা বৈধ নয় এমন সিনট্যাক্স হলে `None` ফেরত দেয়
