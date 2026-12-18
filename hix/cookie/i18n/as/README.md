# hix/cookie

অৱস্থাহীন ডিভাইছৰ Cookie (ডিফল্ট নাম `i`) জাৰীকৰণ, স্বয়ংক্ৰিয় নৱীকৰণ আৰু অসমকালীন ব্যৱহাৰকাৰী পৰিচয় নিষ্কাশন মিডলৱেয়াৰ।

প্ৰতিটো ডিভাইছ পৰিচয় 16 বাইটৰ ক্ৰিপ্টোগ্ৰাফিক ৰেণ্ডম নম্বৰ আৰু 3 বাইটৰ জাৰীকৰণ দিনৰ কোডৰ পৰা গঠিত 26 অক্ষৰৰ base64url ষ্ট্ৰিং। প্ৰথমবাৰ অৱলম্বনত স্বয়ংক্ৰিয়ভাৱে `HttpOnly` দীৰ্ঘম্যাদী Cookie প্ৰেৰণ কৰা হয়; নৱীকৰণৰ অন্তৰাল সময় পূৰ্ণ হোৱাৰ পাছত স্বয়ংক্ৰিয়ভাৱে নৱীকৰণ কৰা হয়, লগতে প্ৰয়োজন অনুসৰি ব্যৱহাৰকাৰী ছেশ্যন ID লেজি লোড কৰাৰ সুবিধাও থাকে।

যদি সাধাৰণ প্ৰত্যয় তালিকাৰ ভিত্তিত পঞ্জীয়নযোগ্য ড'মেইন eTLD+1 স্বয়ংক্ৰিয়ভাৱে নিষ্কাশন কৰি উপ-ড'মেইনসমূহৰ মাজত Cookie ভাগ কৰিবলগীয়া হয়, তেন্তে [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl) সৈতে ব্যৱহাৰ কৰক।

## ব্যৱহাৰৰ উদাহৰণ

`moon.pkg`-ত অন্তৰ্ভুক্ত কৰক:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

মিডলৱেয়াৰ কনফিগাৰ কৰি RPC প্ৰক্ৰিয়াকৰণ ফাংচনত ডিভাইছ আৰু ব্যৱহাৰকাৰীৰ পৰিচয় নিষ্কাশন কৰক:

```moonbit
// ব্যৱহাৰকাৰী পৰিচয় অনুসন্ধান কলবেকসহ মিডলৱেয়াৰ নিৰ্মাণ কৰক
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL ঘূৰাই দিলে অতিথি ব্যৱহাৰকাৰী বুজায়; শূন্য নহ'লে লগইন কৰা ব্যৱহাৰকাৰীৰ ID বুজায়
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// RPC প্ৰক্ৰিয়াকৰণ ফাংচনত প্ৰয়োজন অনুসৰি নিষ্কাশন কৰক (একে বেচৰ ভিতৰত ফলাফল স্বয়ংক্ৰিয়ভাৱে কেচ কৰা হয়)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## ইণ্টাৰফেইচৰ বিৱৰণ

### মিডলৱেয়াৰ আৰু ড'মেইন নীতি

- `CookieI()`：ডিফল্ট ডিভাইছ Cookie মিডলৱেয়াৰ নিৰ্মাণ কৰে (নাম `"i"`、কেৱল বৰ্তমানৰ ড'মেইন、ডিফল্ট নৱীকৰণ সময় 12 দিন)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`：অসমকালীন ব্যৱহাৰকাৰী পৰিচয় বিশ্লেষণৰ কলবেক নিৰ্মাণ কৰি মাউণ্ট কৰে; দ্বিতীয়টোৱে অতিৰিক্তভাৱে `@srv.Request` গ্ৰহণ কৰে
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`：Cookie-ৰ নাম, ড'মেইন নীতি, `Secure` অ্যাট্ৰিবিউট আৰু `X-Forwarded-Host` বিশ্বাস কৰা হয় নে নহয় সেয়া কনফিগাৰ কৰে
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`：নৱীকৰণৰ অন্তৰাল সময় আৰু ক্লকৰ উৎস নিৰ্ধাৰণ কৰে
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`：পূৰ্বৰ ইনষ্টেন্সৰ বাবে অসমকালীন ব্যৱহাৰকাৰী পৰিচয় বিশ্লেষক সেট কৰে বা প্ৰতিস্থাপন কৰে
- `CookieI::wrap(next)`：`@srv.Layer` বাস্তৱায়ন কৰে, ডিভাইছ পৰিচয় আৰু অনুসন্ধান কলবেক অনুৰোধৰ অ্যাট্ৰিবিউটত সন্নিৱিষ্ট কৰে আৰু প্ৰয়োজন অনুসৰি `Set-Cookie` লিখে
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`：Host-Only, স্থিৰ ড'মেইন বা কাস্টম বিশ্লেষণৰ `Domain` নীতি সংজ্ঞায়িত কৰে

### পৰিচয় নিষ্কাশন আৰু ডেটা প্ৰকাৰ

- `extract_device(ctx)`：বৰ্তমানৰ বেচৰ `DeviceId` নিষ্কাশন কৰে; মিডলৱেয়াৰ মাউণ্ট নকৰা হ'লে অস্থায়ীভাৱে নতুন পৰিচয় সৃষ্টি কৰে
- `extract_guest_uid(ctx)`：কনফিগাৰ কৰা অনুসন্ধান কলবেক আহ্বান কৰি `GuestUid` নিষ্কাশন কৰে (লগইন নকৰা হ'লে `0`), আৰু `extract_uid`-ৰ সৈতে বেচৰ ভিতৰৰ কেচ ভাগ কৰে
- `extract_uid(ctx)`：লগইন কৰা ব্যৱহাৰকাৰীৰ `Uid` নিষ্কাশন কৰে; অনুসন্ধানে `0` ঘূৰাই দিলে `NeedSignin` ষ্টেটাছ ত্ৰুটি উৎপন্ন কৰে
- `DeviceId`：`to_bytes()`, `to_base64()` (22 অক্ষৰৰ ৰুটিং কী), `is_new()` আৰু `is_renewed()` প্ৰদান কৰে
- `Uid` / `GuestUid`：ব্যৱহাৰকাৰী পৰিচয়ৰ পেকেজ কৰা প্ৰকাৰ; `val()`-ৰ জৰিয়তে `UInt64` পৰিচয় পোৱা যায়
- `CookieError`：কনফিগাৰেচন যাচাইৰ ত্ৰুটি; ইয়াত `BadDomain`, `BadName` আৰু `message()` অন্তৰ্ভুক্ত

### এনকোডিং আৰু ধ্ৰুৱক সহায়ক

- `b64url_encode(data)` / `b64url_decode(str)`：পেডিংবিহীন base64url এনকোডিং আৰু ডিকোডিং
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`：ড'মেইন মানকীকৰণ আৰু বাক্যগত যাচাইৰ সহায়ক ফাংচন
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`：Cookie-ৰ ডিফল্ট নাম, ডিফল্ট নৱীকৰণ সময় ছেকেণ্ড, ডিভাইছ পৰিচয়ৰ বাইট সংখ্যা আৰু বৈধতাৰ সৰ্বোচ্চ সীমাৰ ধ্ৰুৱকসমূহ
