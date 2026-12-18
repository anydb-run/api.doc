# http/bench

HTTP প্রোটোকলের মৌলিক উপাদান, মিডলওয়্যার পাইপলাইন এবং HTTP/1.1 পাইপলাইনিং সার্ভিসের মাইক্রো-বেঞ্চমার্ক সুট, যা অনুরোধ হেডার পার্সিং, রুটিং ডিস্ট্রিবিউশন এবং মেমোরি পাইপলাইন কানেকশন প্রসেসিংয়ের সময় পরিমাপ করে।

এতে [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) এবং [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) অন্তর্ভুক্ত; বাস্তব লুপব্যাক TCP তুলনার জন্য [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) দেখুন।

## চালানোর পদ্ধতি

Native বা Wasm-GC-এ মেমোরি-লেভেল HTTP মাইক্রো-বেঞ্চমার্ক চালান:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Native, Wasm-GC মাইক্রো-বেঞ্চমার্ক এবং লুপব্যাক TCP তুলনামূলক পরীক্ষা এক ক্লিকে চালান:

```bash
bun ./http/bench/script/run.js
```

## মূল্যায়নের আইটেম

- `headers_get_set_64`: `Headers`-এর কেস-অনসেঞ্সিটিভ অনুসন্ধান, সেটিং এবং ডিলিট অপারেশন
- `cookie_get_multi_64`: `@base.cookie_get` ব্যবহার করে একাধিক কী-ভ্যালু জোড়াযুক্ত `Cookie` অনুরোধ হেডার থেকে নির্দিষ্ট ফিল্ড নির্গত করা
- `router_mw_put_16`: `Cors`, `RealIp` এবং `TraceLog` মিডলওয়্যার স্ট্যাকের মধ্য দিয়ে `Router`-এর `PUT` রুটিং ডিস্ট্রিবিউশন
- `h1_pipe_get_20` / `h1_pipe_put_10`: `@h1.serve_conn` দ্বারা মেমোরি পাইপলাইনে HTTP/1.1 পাইপলাইনিং `GET` এবং `PUT` অনুরোধ প্রক্রিয়াকরণ
