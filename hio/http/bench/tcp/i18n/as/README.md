# http/bench/tcp

HTTP/1.1 লুপবেক TCP ছাৰ্ভাৰৰ থ্ৰুপুট তুলনামূলক বেঞ্চমাৰ্ক — একেটা স্থানীয় লুপবেক সমান্তৰাল চাপ পৰীক্ষাত স্ব-বিকাশিত [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) আৰু আনুষ্ঠানিক `moonbitlang/core/async/http` ছাৰ্ভাৰৰ কাৰ্যক্ষমতা তুলনা।

মেমৰি-স্তৰৰ সূক্ষ্ম বেঞ্চমাৰ্ক [http/bench](https://github.com/anydb-run/api/tree/main/http/bench)ত দেখা যাব।

## চলোৱাৰ পদ্ধতি

এই বেঞ্চমাৰ্কে কেৱল Native লক্ষ্য সমৰ্থন কৰে; ইয়াক পোনপটীয়াকৈ চলাব পাৰি অথবা সংকলন স্ক্ৰিপ্টৰে থ্ৰুপুটৰ তুলনা প্ৰদৰ্শন কৰিব পাৰি:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## পৰীক্ষা প্ৰকল্প

- `tcp_get_c1_300`: এটা স্থিৰ সংযোগৰে ক্ৰমে `GET /health` অনুৰোধ পঠোৱা
- `tcp_get_c16_1600`: বহু সমান্তৰাল স্থিৰ সংযোগৰে `GET /health` অনুৰোধ পঠোৱা
- `tcp_put128_c16_1600`: বহু সমান্তৰাল স্থিৰ সংযোগৰে 128 বাইটৰ পেইলোডসহ `PUT /echo` ইক' অনুৰোধ পঠোৱা
