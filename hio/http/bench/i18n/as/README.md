# http/bench

HTTP প্ৰটকলৰ মৌলিক উপাদান, মিডলৱেয়াৰ পাইপলাইন আৰু HTTP/1.1 পাইপলাইনিং সেৱাৰ মাইক্ৰ'বেঞ্চমাৰ্ক সূট — অনুৰোধ হেডাৰ বিশ্লেষণ, ৰুটিং বিতৰণ আৰু মেম'ৰি পাইপ সংযোগ প্ৰক্ৰিয়াকৰণৰ সময় জুখে।

[http/base](https://github.com/anydb-run/api/tree/main/http/base)、[http/srv](https://github.com/anydb-run/api/tree/main/http/srv)、[http/mw](https://github.com/anydb-run/api/tree/main/http/mw) আৰু [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) অন্তৰ্ভুক্ত; বাস্তৱ লুপবেক TCP তুলনাৰ বাবে [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) চাওক।

## চলাই দিয়াৰ ধৰণ

Native বা Wasm-GC-ত মেম'ৰি-স্তৰৰ HTTP মাইক্ৰ'বেঞ্চমাৰ্ক চলাই দিয়ক:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

এক ক্লিকত Native, Wasm-GC মাইক্ৰ'বেঞ্চমাৰ্ক আৰু লুপবেক TCP তুলনামূলক পৰীক্ষা চলাই দিয়ক:

```bash
bun ./http/bench/script/run.js
```

## মূল্যায়ন প্ৰকল্প

- `headers_get_set_64`: `Headers`-ৰ কেছ-অসংবেদনশীল অনুসন্ধান, সেট আৰু মুছুন কৰাৰ কাৰ্য
- `cookie_get_multi_64`: `@base.cookie_get`-এ বহু কী-মানযুক্ত `Cookie` অনুৰোধ হেডাৰৰ পৰা নিৰ্দিষ্ট ক্ষেত্ৰ উলিওৱা
- `router_mw_put_16`: `Cors`, `RealIp` আৰু `TraceLog` মিডলৱেয়াৰ ষ্টেকৰ মাজেৰে `Router`-ৰ `PUT` ৰুটিং বিতৰণ
- `h1_pipe_get_20` / `h1_pipe_put_10`: মেম'ৰি পাইপত `@h1.serve_conn`-ৰ HTTP/1.1 পাইপলাইনিং `GET` আৰু `PUT` অনুৰোধ প্ৰক্ৰিয়াকৰণ
