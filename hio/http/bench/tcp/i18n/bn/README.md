# http/bench/tcp

HTTP/1.1 লুপব্যাক TCP সার্ভার থ্রুপুট তুলনা বেঞ্চমার্ক, একই স্থানীয় লুপব্যাক কনকারেন্ট প্রেশার টেস্টে স্ব-উন্নয়নকৃত [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) এবং অফিসিয়াল `moonbitlang/core/async/http` সার্ভার পারফরম্যান্স তুলনা।

মেমরি-লেভেল মাইক্রোবেঞ্চমার্ক দেখুন [http/bench](https://github.com/anydb-run/api/tree/main/http/bench)।

## চালানোর পদ্ধতি

এই বেঞ্চমার্ক কেবল Native টার্গেট সমর্থন করে, সরাসরি চালাতে পারেন অথবা সামারি স্ক্রিপ্টের মাধ্যমে থ্রুপুট তুলনা আউটপুট করতে পারেন:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## মূল্যায়ন আইটেম

- `tcp_get_c1_300`: একটি স্থায়ী কানেকশনে ধারাবাহিক `GET /health` অনুরোধ
- `tcp_get_c16_1600`: একাধিক কনকারেন্ট স্থায়ী কানেকশনে `GET /health` অনুরোধ
- `tcp_put128_c16_1600`: একাধিক কনকারেন্ট স্থায়ী কানেকশনে 128 বাইট পেলোযুক্ত `PUT /echo` ইকো অনুরোধ প্রেরণ
