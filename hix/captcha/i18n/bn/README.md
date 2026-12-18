# hix/captcha

`hix` RPC সার্ভারের জন্য ক্লিক-ভিত্তিক ক্যাপচা মিডলওয়্যার ও ওয়্যার প্রোটোকল প্যাকেজিং।

HTTP রুটিং মিডলওয়্যার মাউন্ট করলে স্বয়ংক্রিয়ভাবে `POST /captcha` মাধ্যমে প্রশ্ন পাঠানো হয় এবং RPC প্রসেসিং ফাংশনে `extract_captcha` কল করলে ব্যাচ অনুরোধের এক্সটেনশন পেইলোড থেকে ব্যবহারকারীর ক্লিকের কোঅর্ডিনেট ডিকোড করা হয়, নিম্নস্তরের যাচাইকরণ কল করা হয় এবং ব্যর্থতা বা তথ্য অনুপস্থিতিতে স্বয়ংক্রিয়ভাবে নতুন প্রশ্ন ও `Captcha` স্ট্যাটাস ফ্রেম পাঠানো হয়।

নিম্নস্তরের পার্টিকল ক্যাপচা ইঞ্জিন: [captcha](https://github.com/anydb-run/api/tree/main/captcha); Valkey/Redis-ভিত্তিক স্টেটলেস সিড সংরক্ষণ: [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk)।

## ব্যবহারের উদাহরণ

`moon.pkg`-এ ইমপোর্ট করুন:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

ক্যাপচা মিডলওয়্যার মাউন্ট করুন এবং সুরক্ষিত RPC এন্ডপয়েন্টে যাচাইকরণ তথ্য নির্বাচন করুন:

```moonbit
// নিম্নস্তরের ক্যাপচা ইনস্ট্যান্স ইনিশিয়ালাইজ করে মিডলওয়্যার মাউন্ট করুন (ডিফল্ট: POST /captcha লিসেন করে)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// মানুষ-যন্ত্র যাচাই প্রয়োজন এমন RPC ইন্টারফেসের ভেতরে এক্সট্র্যাক্টর কল করুন
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## ইন্টারফেস বিবরণ

### মিডলওয়্যার ও এক্সট্র্যাক্টর

- `DEFAULT_CAPTCHA_PATH`: ডিফল্ট চ্যালেঞ্জ-জেনারেটিং রুট পাথ `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: ক্লিক-উত্তর এক্সটেনশন পেইলোডের সর্বোচ্চ অনুমোদিত বাইট সংখ্যা
- `CaptchaLayer(cap, path?)`: `@srv.Layer` বাস্তবায়ন করে; `POST <path>` ইন্টারসেপ্ট করে `icode`-এনকোড করা চ্যালেঞ্জ ফেরত দেয় ও `Cache-Control: no-store` সেট করে, একই সঙ্গে নিম্নপরিবর্তী RPC-র জন্য যাচাইকরণ ব্যাকএন্ড ইনজেক্ট করে
- `Captcha()`: ক্যাপচা পাস হয়েছে—এই নির্দেশক টাইপ
- `extract_captcha(ctx)`: `ctx.captcha_answer()` থেকে ক্লিক-উত্তর ডিকোড করে যাচাই করে (একই ব্যাচে মাত্র একবার); অনুপস্থিত বা যাচাই ব্যর্থ হলে নতুন চ্যালেঞ্জ তৈরি করে এবং এনকোড করা পেইলোডসহ `Status(Captcha, ...)` প্যাকেজ পাঠায়

### ওয়্যার প্রোটোকল ও এনকোডিং সহায়ক

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: নির্দিষ্ট ১৬ বাইটের ক্যাপচা সিডের প্যাকেজ টাইপ
- `WireKind` / `WireRound` / `WireChallenge`: ফ্রন্টএন্ডের `Captcha.hix`-এর সঙ্গে সামঞ্জস্যপূর্ণ চ্যালেঞ্জের ওয়্যার প্রোটোকল স্ট্রাকচার; `icode_encode()` ও `icode_decode(bytes, limit?)` সমর্থন করে
- `ClickAnswer`: ফ্রন্টএন্ড থেকে জমা করা উত্তরের স্ট্রাকচার, যাতে `seed` ও `clicks` কোঅর্ডিনেট অ্যারে থাকে
- `encode_challenge(ch)`: `@captcha.Challenge`-কে `WireChallenge`-এ রূপান্তর করে বাইটে এনকোড করে
- `decode_click_answer(bytes)`: ক্লায়েন্টের উত্তর ডিকোড করে `(seed, Array[@captcha.Click])` ফেরত দেয়
