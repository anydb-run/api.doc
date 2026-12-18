# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) দ্বারা উদাহরণ অ্যাপ্লিকেশনের জন্য স্বয়ংক্রিয়ভাবে জেনারেট করা RPC রুট ডিসপ্যাচ ও প্যারামিটার এনকোড-ডিকোড গ্লু প্যাকেজ, অনুগ্রহ করে ম্যানুয়ালি সম্পাদনা করবেন না।

[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) এবং [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) -এর সমস্ত পাবলিক অ্যাসিঙ্ক ফাংশন সম্মিলিত করে স্থিতিশীল সংখ্যাগত ফাংশন ID কনস্ট্যান্ট, সার্ভার এন্ডপয়েন্ট অ্যাডাপ্টার এবং এক-ক্লিক মাউন্ট ফাংশন প্রদান করে।

## পুনরায় জেনারেট

`demo/app/api`-এর ইন্টারফেস সংজ্ঞা পরিবর্তন করার পর কোড জেনারেটর চালিয়ে এই প্যাকেজ ও ফ্রন্টএন্ড ঘোষণা রিফ্রেশ করুন:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## ইন্টারফেস এক্সপোর্ট

- `mount(router, cfg?)`: `PUT /todo` ও `PUT /probe` রুট `@srv.Router`-এ মাউন্ট করে রাউটার রিটার্ন করে
- `todo_service(cfg?)` / `probe_service(cfg?)`: যথাক্রমে সংশ্লিষ্ট গ্রুপের `@core.RpcService` ইনস্ট্যান্স তৈরি করে
- `TodoHandler` / `ProbeHandler`: `@core.RpcHandler`-এর স্ট্যাটিক ডিসপ্যাচারার টাইপ
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: প্রতিটি রিমোট প্রসেসের সংশ্লিষ্ট `UInt32` ফাংশন ID কনস্ট্যান্ট
