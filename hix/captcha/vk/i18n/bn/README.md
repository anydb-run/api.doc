# hix/captcha/vk

Redis / Valkey-ভিত্তিক স্টেটলেস ক্লিক ক্যাপচা সিড সংরক্ষণ ব্যাকএন্ড।

[captcha](https://github.com/anydb-run/api/tree/main/captcha)-এর `Store` ট্রেট বাস্তবায়ন করে, ইতিমধ্যে জারি করা চ্যালেঞ্জের হেক্সাডেসিমেল সিড TTL-সহ কী হিসেবে Valkey বা Redis-এ লেখে এবং যাচাইকরণের সময় রিপ্লে প্রতিরোধে অ্যাটমিক ডিলিশন করে; এটি মাল্টি-ইনস্ট্যান্স সার্ভিস ও Cloudflare Workers-এর স্টেটলেস ডিপ্লয়মেন্টের জন্য উপযুক্ত।

ক্যাপচা মিডলওয়্যার ও লাইন প্রোটোকল প্যাকেজিংয়ের জন্য [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) এবং Valkey ক্লায়েন্টের জন্য [vk](https://github.com/anydb-run/api/tree/main/vk) দেখুন।

## ব্যবহারের উদাহরণ

`moon.pkg`-এ এটি ইনক্লুড করুন:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

`@vk_client.Executor` বাস্তবায়নকারী যেকোনো ক্লায়েন্ট ইনস্ট্যান্স পাঠিয়ে স্টোর তৈরি করুন এবং ক্যাপচা সার্ভিসের সঙ্গে সংযুক্ত করুন:

```moonbit
// Valkey ক্লায়েন্ট বা Peer ক্লায়েন্ট ব্যবহার করে স্টোর তৈরি করুন (ডিফল্ট কী প্রিফিক্স "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## ইন্টারফেস বিবরণ

- `VkCaptchaStore(exec, prefix?)`: `@vk_client.Executor`-ভিত্তিক ক্যাপচা স্টোর তৈরি করে; ডিফল্ট কী প্রিফিক্স হলো `"cap:"`
- `Store::put(seed, ttl_s~)`: `SET <prefix><hex_seed> 1 EX <ttl_s>` নির্বাহ করে যাচাইয়ের অপেক্ষায় থাকা সিড লেখে
- `Store::del(seed)`: `DEL <prefix><hex_seed>` নির্বাহ করে সিডটি ব্যবহার করে এবং সেটি বিদ্যমান ছিল কি না তা ফেরত দেয়; অধঃস্তরের ট্রান্সমিশন বা প্রোটোকল-সংক্রান্ত যেকোনো ত্রুটি একীভূতভাবে `StoreError`-এ রূপান্তরিত হয়
