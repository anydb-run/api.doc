# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) দ্বাৰা উদাহৰণমূলক এপ্লিকেচনৰ বাবে স্বয়ংক্ৰিয়ভাৱে জেনেৰেট কৰা RPC ৰুট বিতৰণ আৰু পেৰামিটাৰ এনকোডিং/ডিকোডিং গ্লু পেকেজ; দয়াকৈ হাতেৰে সম্পাদনা নকৰিব।

[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) আৰু [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) ৰ সকলো প্ৰকাশিত এছিংক্ৰনাছ ফাংচন সংকলন কৰি স্থিৰ সংখ্যাত্মক ফাংচন ID কনষ্টেণ্ট, ছাৰ্ভাৰ এণ্ডপইণ্ট এডাপ্টাৰ আৰু এক ক্লিকত মাউণ্ট কৰিব পৰা ফাংচন প্ৰদান কৰে।

## পুনৰ জেনেৰেট কৰক

`demo/app/api`-ৰ অধীনস্থ ইণ্টাৰফেচ সংজ্ঞা সলনি কৰাৰ পিছত, কোড জেনেৰেটাৰ চলাই এই পেকেজ আৰু ফ্ৰণ্টএণ্ড ঘোষণাসমূহ পুনৰ্নিৰ্মাণ কৰক:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## ইণ্টাৰফেচ এক্সপ'ৰ্ট কৰক

- `mount(router, cfg?)`: `PUT /todo` আৰু `PUT /probe` ৰুটসমূহ `@srv.Router`-ত মাউণ্ট কৰি ৰাউটাৰ ঘূৰাই দিয়ে
- `todo_service(cfg?)` / `probe_service(cfg?)`: ক্ৰমে সংশ্লিষ্ট গ্ৰুপৰ `@core.RpcService` ইনষ্টেন্স নিৰ্মাণ কৰে
- `TodoHandler` / `ProbeHandler`: `@core.RpcHandler`-ৰ ষ্টেটিক ডিছ্পেচাৰ টাইপ বাস্তৱায়ন কৰে
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: প্ৰতিটো দূৰৱৰ্তী প্ৰক্ৰিয়াৰ সংশ্লিষ্ট `UInt32` ফাংচন ID কনষ্টেণ্টসমূহ
