# hix/cookie

স্টেটলেস ডিভাইস Cookie (ডিফল্ট নাম `i`) ইস্যু, স্বয়ংক্রিয় রিনিউয়াল এবং অ্যাসিনক্রোনাস ইউজার পরিচয় উত্তোলন মিডিলওয়্যার।

প্রতিটি ডিভাইস আইডেন্টিফায়ার ১৬ বাইট ক্রিপ্টোগ্রাফিক র্যান্ডম ডেটা ও ৩ বাইট ইস্যু দিনের সংখ্যাকে ২৬ অক্ষরের base64url স্ট্রিং-এ এনকোড করে। প্রথম অ্যাক্সেসে স্বয়ংক্রিয়ভাবে `HttpOnly` দীর্ঘমেয়াদী Cookie প্রদান করা হয়, রিনিউয়াল ব্যবধান পূরণের পর স্বয়ংক্রিয়ভাবে রোলিং রিনিউয়াল হয়, একইসঙ্গে প্রয়োজন অনুযায়ী ইউজার সেশন ID লেজি-লোড সমর্থিত।

পাবলিক সফিক্স লিস্টের ভিত্তিতে রিজিস্টারেবল ডোমেইন eTLD+1 স্বয়ংক্রিয়ভাবে নিষ্কাশন করে সাবডোমেইন জুড়ে Cookie শেয়ার করতে হলে [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl) ব্যবহার করুন।

## ব্যবহারের উদাহরণ

`moon.pkg`-এ ইমপোর্ট করুন:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

মিডিলওয়্যার কনফিগিউর করুন এবং RPC প্রসেসিং ফাংশনে ডিভাইস ও ইউজার পরিচয় উত্তোলন করুন:

```moonbit
// ইউজার পরিচয় কুয়েরি ক্যালব্যাকসহ মিডিলওয়্যার তৈরি
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL ফেরত দিলে অতিথি নির্দেশ করে, শূন্য-নয় হলে লগইন ইউজার আইডি নির্দেশ করে
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// RPC প্রসেসিং ফাংশনে প্রয়োজন অনুযায়ী উত্তোলন (একই ব্যাচে ফলাফল স্বয়ংক্রিয়ভাবে ক্যাশে হয়)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## ইন্টারফেস নির্দেশিকা

### মিডিলওয়্যার ও ডোমেইন নীতি

- `CookieI()` : ডিফল্ট ডিভাইস Cookie মিডিলওয়্যার তৈরি করে (নাম `"i"`, শুধু বর্তমান ডোমেইন, ডিফল্ট ১২ দিনের রিনিউয়াল)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)` : অ্যাসিনক্রোনাস ইউজার পরিচয় রিজলভ ক্যালব্যাক তৈরি ও মাউন্ট করে; পরেটি অতিরিক্তভাবে `@srv.Request` গ্রহণ করে
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)` : Cookie নাম, ডোমেইন নীতি, `Secure` অ্যাট্রিবিউট এবং `X-Forwarded-Host` আস্থার নির্ধারণ
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)` : রিনিউয়াল ব্যবধান ও ক্লক সোর্স সেট করা
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`：বিদ্যমান ইনস্ট্যান্সে অ্যাসিংক্রোনাস ব্যবহারকারী-পরিচয় পার্সার সেট বা প্রতিস্থাপন করে
- `CookieI::wrap(next)`：`@srv.Layer` বাস্তবায়ন করে, ডিভাইস-পরিচয় ও কোয়েরি-কলব্যাক অনুরোধ-বৈশিষ্ট্যে ইনজেক্ট করে এবং প্রয়োজনে `Set-Cookie` লেখে
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`：Host-Only, স্থির ডোমেইন বা কাস্টম পার্সিং-ভিত্তিক `Domain` নীতি সংজ্ঞায়িত করে

### পরিচয় নিষ্কাশন ও ডেটা-ধরন

- `extract_device(ctx)`：বর্তমান ব্যাচের `DeviceId` নিষ্কাশন করে; মিডলওয়্যার মাউন্ট না থাকলে অস্থায়ীভাবে নতুন পরিচয় তৈরি করে
- `extract_guest_uid(ctx)`：সংরচিত কোয়েরি-কলব্যাক ডেকে `GuestUid` নিষ্কাশন করে (লগইন না থাকলে `0`), এবং `extract_uid`-এর সঙ্গে ব্যাচ-ভেতরের ক্যাশ শেয়ার করে
- `extract_uid(ctx)`：লগইন-করা ব্যবহারকারীর `Uid` নিষ্কাশন করে; কোয়েরি `0` ফেরত দিলে `NeedSignin` স্ট্যাটাস-ত্রুটি ফেলে
- `DeviceId`：`to_bytes()`, `to_base64()` (২২ অক্ষরের রুটিং-কী), `is_new()` ও `is_renewed()` প্রদান করে
- `Uid` / `GuestUid`：ব্যবহারকারী-পরিচয়ের ওয়েপ-ধরন, `val()`-এর মাধ্যমে `UInt64` পরিচয় পাওয়া যায়
- `CookieError`：কনফিগারেশন-যাচাই-ত্রুটি, যার মধ্যে `BadDomain`, `BadName` ও `message()` রয়েছে

### এনকোডিং ও ধ্রুবক-সহায়ক

- `b64url_encode(data)` / `b64url_decode(str)`：প্যাডিংবিহীন base64url এনকোডিং ও ডিকোডিং
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`：ডোমেইন-স্বাভাবিকীকরণ ও সংকরন-যাচাইয়ের সহায়ক ফাংশন
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`：Cookie-এর ডিফল্ট-নাম, ডিফল্ট নবায়ন-সেকেন্ড, ডিভাইস-পরিচয়ের বাইট-সংখ্যা ও বৈধতা-সীমা ধ্রুবক
