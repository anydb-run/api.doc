# demo/app

ক্রস-টার্গেট ফুল-স্ট্যাক উদাহরণ অ্যাপ্লিকেশনের মূল রুটিং অ্যাসেম্বলি প্যাকেজ, যা Native এবং Cloudflare Workers উভয় পরিবেশেই চলতে সক্ষম।

কোড জেনারেটরের উৎপাদিত `/todo` ও `/probe` RPC সেবা, হেলথ চেক এন্ডপয়েন্ট `/health`, ক্লিক-ক্যাপচা, ডিভাইস কুকি, রিকোয়েস্ট বডি লিমিটিং, CORS, রিয়েল IP রেজোলিউশন এবং ট্রেস লগ মিডলওয়্যার একত্রিত করে।

উদাহরণ ইন্টারফেস সংজ্ঞা দেখুন [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) এবং [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), জেনারেটেড কোড দেখুন [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen)।

## ব্যবহারের উদাহরণ

`moon.pkg`-এ ইমপোর্ট করুন:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

রুটিং সেবা বিল্ড করে হোস্ট HTTP সার্ভারে মাউন্ট করুন:

```moonbit
// ডিফল্ট ইন-মেমরি ক্যাপচা স্টোর দিয়ে সেবা ইনস্ট্যান্স বিল্ড করুন
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// অথবা কাস্টম ক্যাপচা স্টোর স্পষ্টভাবে পাস করুন (যেমন @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

ফুল-এন্ড ইন্টিগ্রেশন টেস্ট চালিয়ে হেলথ চেক, ক্যাপচা, ব্যাচ RPC, স্ট্রিমিং পুশ এবং প্রোব ইন্টারফেস যাচাই করুন:

```bash
moon test demo/app
```

## ইন্টারফেস বিবরণ

- `DEFAULT_BODY_LIMIT`: ডিফল্ট রিকোয়েস্ট বডির বাইট সীমা, স্থিরভাবে 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: ইন-মেমরি ক্যাপচা স্টোর ব্যবহার করে সম্পূর্ণ `@srv.Service` বিল্ড করে; বৈধ দৈর্ঘ্যের সল্ট না দিলে স্বয়ংক্রিয়ভাবে এলোমেলো সল্ট তৈরি করে
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: যেকোনো `@captcha.Store` ইমপ্লিমেন্টেশনকারী স্টোর ব্যাকএন্ড দিয়ে রুটিং সেবা বিল্ড করে; ক্রমানুসারে হেলথ চেক, জেনারেটেড RPC রুট এবং `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog` মাউন্ট করে
- `reset_demo_state()`: উদাহরণের ইন-মেমরি টু-ডু স্টোরের অবস্থা রিসেট করে (টেস্ট আইসোলেশনের জন্য)
