# hix/cookie/psl

সাধাৰণ পছতালি তালিকাভিত্তিক পঞ্জীয়নযোগ্য ড'মেইন বিশ্লেষণ আৰু Cookie ড'মেইন নীতি সম্প্ৰসাৰণ।

অন্তৰ্নিহিত নিয়ম-ভঁৰালৰ ভিত্তিত বহুস্তৰীয় সাধাৰণ পছতালি আঁতৰাই প'ৰ্ট আৰু অবৈধ অক্ষৰ পৰীক্ষা কৰে, [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie)-ৰ বাবে উপ-ড'মেইনসমূহৰ মাজত কুকি স্বয়ংক্ৰিয়ভাৱে ভাগ কৰাৰ `CookieDomain` নীতি প্ৰদান কৰে।

## ব্যৱহাৰৰ উদাহৰণ

`moon.pkg`-ত অন্তৰ্ভুক্ত কৰক:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

অনুৰোধৰ পঞ্জীয়নযোগ্য ড'মেইন স্বয়ংক্ৰিয়ভাৱে নিষ্কাশন কৰি ডিভাইচৰ Cookie ভাগ কৰক:

```moonbit
// api.example.com.cn ৰ Cookie Domain স্বয়ংক্ৰিয়ভাৱে example.com.cn হিচাপে নিৰ্ধাৰণ কৰে
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// পঞ্জীয়নযোগ্য ড'মেইন পৃথকভাৱে বিশ্লেষণ আৰু পৰীক্ষা কৰে
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## ইণ্টাৰফেচৰ বিৱৰণ

- `auto_tld()`: অনুৰোধৰ ড'মেইন অনুসৰি গণনা কৰা পঞ্জীয়নযোগ্য ড'মেইন eTLD+1-ৰ `@cookie.CookieDomain` নীতি ঘূৰাই দিয়ে; একক-লেবেল ড'মেইন, IP বা কেৱল সাধাৰণ পছতালি পোৱা গ'লে Host-Only-লৈ পিছুৱাই যায়
- `fixed(domain)`: ইনপুটটো বৈধ আৰু সাধাৰণ পছতালি নহোৱা পঞ্জীয়নযোগ্য ড'মেইন নে নহয় পৰীক্ষা কৰে; পৰীক্ষাত উত্তীৰ্ণ হ'লে স্থিৰ `@cookie.CookieDomain` নিৰ্মাণ কৰে, অন্যথা `@cookie.CookieError::BadDomain` উৎপন্ন কৰে
- `registrable_domain(host)`: মানকীকৃত হোষ্টনেমৰ (প'ৰ্ট, শেষৰ বিন্দু আঁতৰাই আৰু সৰু অক্ষৰলৈ ৰূপান্তৰ কৰা) অনুৰূপ eTLD+1 বিশ্লেষণ কৰে; ইনপুটটো IP, localhost, কেৱল সাধাৰণ পছতালি বা বাক্যগতভাৱে অবৈধ হ'লে `None` ঘূৰাই দিয়ে
