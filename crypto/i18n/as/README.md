# crypto

সম্পূৰ্ণ MoonBit-ত বাস্তৱায়িত এনক্ৰিপচন প্ৰিমিটিভ আৰু ৰেণ্ডম বাইট সম্প্ৰসাৰণ লাইব্ৰেৰী; Native আৰু Wasm-GC—দুয়োটা লক্ষ্য সমৰ্থন কৰে, ৰানটাইমৰ অন্তৰ্নিহিত ক্ৰিপ্টোগ্ৰাফি বাইণ্ডিংৰ ওপৰত নিৰ্ভৰশীল নহয়।

SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 আৰু স্থিৰ-সময়ৰ তুলনা অন্তৰ্ভুক্ত কৰে; PostgreSQL-ৰ SCRAM-SHA-256 / MD5 প্ৰমাণীকৰণ আৰু হেছ কোডিংৰ প্ৰয়োজন পূৰণ কৰে। Native পৰিৱেশত ৰেণ্ডম বাইটবোৰ প্লেটফৰ্মৰ ক্ৰিপ্টোগ্ৰাফি ইণ্টাৰফেচৰ জৰিয়তে ছিষ্টেমৰ এণ্ট্ৰপি উৎসৰ পৰা পঢ়ি লয়, আৰু Cloudflare Workers-ৰ দৰে Wasm-GC হোষ্ট পৰিৱেশত হুকৰ জৰিয়তে হোষ্টৰ ৰেণ্ডম উৎস সন্নিৱেশ কৰিব পাৰি।

## ব্যৱহাৰৰ উদাহৰণ

`moon.pkg`-ত অন্তৰ্ভুক্ত কৰক:

```moonbit
import {
  "anydb/api/crypto",
}
```

বাৰ্তাৰ হেছ, কী উৎপাদন আৰু স্থিৰ-সময়ৰ পৰীক্ষা সম্পন্ন কৰক:

```moonbit
// SHA-256 আৰু HMAC-SHA256 হেছ গণনা কৰক
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// SCRAM-SHA-256 নিয়ম অনুসৰি PBKDF2 কী উৎপাদন সম্পন্ন কৰক
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// সময়-ভিত্তিক চাইড-চেনেল ৰোধ কৰিবলৈ স্থিৰ-সময়ৰ তুলনা ব্যৱহাৰ কৰক
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

অপাৰেটিং ছিষ্টেমৰ ৰেণ্ডম ডিভাইচ নথকা পৰিৱেশত (যেনে Cloudflare Workers), আৰম্ভণিৰ সময়ত হোষ্টৰ ৰেণ্ডম উৎস পঞ্জীয়ন কৰক:

```moonbit
// হোষ্টে প্ৰদান কৰা ক্ৰিপ্টোগ্ৰাফিক-মানৰ ৰেণ্ডম বাইট জেনেৰেটৰ সন্নিৱেশ কৰক
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## ইণ্টাৰফেচৰ বিৱৰণ

### হেছ আৰু প্ৰমাণীকৰণ এলগৰিদম

- `sha256(data)` / `sha256_hex(data)`: SHA-256-ৰ মূল বাইট বা ষ্টেক্সাডেসিমেল ষ্ট্ৰিং হেছ গণনা কৰে
- `sha1(data)` / `sha1_hex(data)`: SHA-1-ৰ মূল বাইট বা ষ্টেক্সাডেসিমেল ষ্ট্ৰিং হেছ গণনা কৰে (যেনে স্ক্ৰিপ্ট হেছ পৰীক্ষা আৰু হেণ্ডশেক গণনা)
- `hmac_sha256(key, msg)`: HMAC-SHA256 বাৰ্তা প্ৰমাণীকৰণ কোড গণনা কৰে
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: PBKDF2-HMAC-SHA256-ৰ পৰা উৎপন্ন কী গণনা কৰে
- `md5(data)` / `md5_hex(data)`: MD5 হেছ গণনা কৰে, PostgreSQL-ৰ পৰম্পৰাগত MD5 প্ৰমাণীকৰণৰ বাবে ব্যৱহাৰ কৰা হয়
- `constant_time_eq(a, b)`: সমদৈৰ্ঘ্যৰ বাইট স্লাইচৰ স্থিৰ-সময়ৰ তুলনা কৰে

### কোডিং আৰু সুৰক্ষিত ৰেণ্ডম

- `hex_encode(data)` / `hex_decode(str)`: অল্পায়তন ষ্টেক্সাডেসিমেল কোডিং আৰু কঠোৰভাৱে সমদৈৰ্ঘ্যৰ ASCII ষ্টেক্সাডেসিমেল ডিকোডিং কৰে; বাতিক্ৰম অসঠিক হ'লে `CryptoError` উৎপন্ন কৰে
- `base64_encode(data)` / `base64_decode(str)`: মানক Base64 এনকোডিং আৰ
- `base64url_encode(data)` / `base64url_decode(str)`：পেডিং-বিহীন URL-সুৰক্ষিত Base64 (RFC 4648) এনকোড-ডিকোড, অন্তিম বিটসমূহ যাচাই কৰি বৈধ নোহোৱা ইনপুটত `CryptoError` উৎপন্ন কৰে
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`：সুৰক্ষিত ৰেণ্ডম বাইট প্ৰাপ্ত কৰা, কাষ্টম ৰেণ্ডম সৰোতৰ হুক পঞ্জীয়ন কৰা আৰু বৰ্তমানৰ পৰিৱেশত ব্যৱহাৰযোগ্য CSPRNG আছে নে নাই পৰীক্ষা কৰা

মূল ক'ড আৰু ইউনিট টেষ্টৰ বাবে [crypto](https://github.com/anydb-run/api/tree/main/crypto) চাওক।
