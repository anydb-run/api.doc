# demo/app

ক্ৰছ-টাৰ্গেট ফুল-ষ্টেক উদাহৰণ এপ্লিকেচনৰ মূল ৰাউটিং এছেম্বলি পেকেজ, যিয়ে Native আৰু Cloudflare Workers—দুয়োটাতে চলিব পাৰে।

ক’ড জেনেৰেটৰে তৈয়াৰ কৰা `/todo` আৰু `/probe` RPC সেৱা, স্বাস্থ্য পৰীক্ষা এণ্ডপইণ্ট `/health`, ক্লিক কেপচা, ডিভাইচ Cookie, অনুৰোধ-বডি লিমিটিং, CORS, বাস্তৱ IP পাৰ্সিং আৰু লিংক লগিং মিডলৱেৰসমূহ একত্ৰিত কৰে।

উদাহৰণ ইণ্টাৰফেচৰ সংজ্ঞা [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) আৰু [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe)-ত, আৰু জেনেৰেট কৰা ক’ড [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen)-ত চাওক।

## ব্যৱহাৰৰ উদাহৰণ

`moon.pkg`-ত অন্তৰ্ভুক্ত কৰক:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

ৰাউটিং সেৱা নিৰ্মাণ কৰি হোষ্ট HTTP ছাৰ্ভাৰত মাউণ্ট কৰক:

```moonbit
// ডিফল্ট মেমৰি কেপচা ষ্ট’ৰ ব্যৱহাৰ কৰি সেৱা ইনষ্টেন্স নিৰ্মাণ কৰক
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// অথবা কাষ্টম কেপচা ষ্ট’ৰ (যেনে @captcha_vk.VkCaptchaStore) স্পষ্টভাৱে পাৰি দিনু
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

ফুল-এণ্ড ইণ্টিগ্ৰেচন টেষ্ট চলাই স্বাস্থ্য পৰীক্ষা, কেপচা, বাল্ক RPC, ষ্ট্ৰীমিং পুশ আৰু প্ৰ’ব ইণ্টাৰফেচ পৰীক্ষা কৰক:

```bash
moon test demo/app
```

## ইণ্টাৰফেচৰ বিৱৰণ

- `DEFAULT_BODY_LIMIT`: অনুৰোধ-বডিৰ ডিফল্ট বাইট সীমা, স্থায়ীভাৱে 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: মেমৰি কেপচা ষ্ট’ৰ ব্যৱহাৰ কৰি সম্পূৰ্ণ `@srv.Service` নিৰ্মাণ কৰে; বৈধ দৈৰ্ঘ্যৰ সল্ট মান নিদিলে স্বয়ংক্ৰিয়ভাৱে এটা যাদৃচ্ছিক সল্ট তৈয়াৰ কৰে।
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: যিকোনো `@captcha.Store` বাস্তৱায়নৰ ষ্ট’ৰ বেকএণ্ড ব্যৱহাৰ কৰি ৰাউটিং সেৱা নিৰ্মাণ কৰে আৰু ক্ৰমানুসৰি স্বাস্থ্য পৰীক্ষা, জেনেৰেট কৰা RPC ৰাউট আৰু `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog` মাউণ্ট কৰে।
- `reset_demo_state()`: উদাহৰণৰ মেমৰিত থকা টু-ডু ষ্ট’ৰৰ অৱস্থা ৰিজেট কৰে (টেষ্ট আইছ’লেচনৰ বাবে)।
