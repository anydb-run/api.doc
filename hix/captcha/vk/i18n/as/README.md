# hix/captcha/vk

Redis / Valkey-ভিত্তিক স্টেটলেছ ক্লিক কেপচা সিড সংৰক্ষণ বেকএণ্ড।

[captcha](https://github.com/anydb-run/api/tree/main/captcha)-ৰ `Store` বৈশিষ্ট্য বাস্তৱায়ন কৰে; ইতিমধ্যে জাৰি কৰা চেঞ্জচৰ হেক্সাডেচিমেল সিড TTL-যুক্ত কী হিচাপে Valkey বা Redis-ত লিখে, আৰু পৰীক্ষাৰ সময়ত পুনঃপ্ৰয়োগ ৰোধ কৰিবলৈ এটমিকভাৱে মচি পেলায়। ই একাধিক ইনষ্টেন্স সেৱা আৰু Cloudflare Workers-ৰ স্টেটলেছ ডিপ্লয়মেণ্টৰ বাবে উপযোগী।

কেপচা মিডলৱেয়াৰ আৰু লাইন প্ৰট'কল এনকেপচুলেচনৰ বাবে [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) চাওক; Valkey ক্লায়েণ্টৰ বাবে [vk](https://github.com/anydb-run/api/tree/main/vk) চাওক।

## ব্যৱহাৰৰ উদাহৰণ

`moon.pkg`-ত অন্তৰ্ভুক্ত কৰক:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

`@vk_client.Executor` বাস্তৱায়ন কৰা যিকোনো ক্লায়েণ্ট ইনষ্টেন্স পাঠাই সংৰক্ষণ গঠন কৰক আৰু কেপচা সেৱাৰ সৈতে সংযোগ কৰক:

```moonbit
// Valkey ক্লায়েণ্ট বা Peer ক্লায়েণ্ট ব্যৱহাৰ কৰি সংৰক্ষণ গঠন কৰক (ডিফল্ট কী প্ৰিফিক্স "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## ইণ্টাৰফেচৰ বিৱৰণ

- `VkCaptchaStore(exec, prefix?)`: `@vk_client.Executor`-ভিত্তিক কেপচা সংৰক্ষণ গঠন কৰে, ডিফল্ট কী প্ৰিফিক্স হৈছে `"cap:"`
- `Store::put(seed, ttl_s~)`: `SET <prefix><hex_seed> 1 EX <ttl_s>` নিষ্পাদন কৰি পৰীক্ষাৰ বাবে অপেক্ষা কৰা সিড লিখে
- `Store::del(seed)`: `DEL <prefix><hex_seed>` নিষ্পাদন কৰি সিড ব্যৱহাৰ কৰি পেলায় আৰু ই আছিল নে নহয় সেয়া ঘূৰাই দিয়ে; অন্তৰ্নিহিত ট্ৰান্সমিছন বা প্ৰট'কলৰ যিকোনো ত্ৰুটি একেৰাহে `StoreError`-লৈ ৰূপান্তৰ কৰে
