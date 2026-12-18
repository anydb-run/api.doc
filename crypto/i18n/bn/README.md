# crypto

সম্পূর্ণ MoonBit-এ বাস্তবায়িত এনক্রিপশন প্রিমিটিভ ও র‍্যান্ডম বাইট সম্প্রসারণ লাইব্রেরি, যা Native ও Wasm-GC—উভয় টার্গেটই সমর্থন করে এবং রানটাইমের অন্তর্নিহিত ক্রিপ্টোগ্রাফি বাইন্ডিংয়ের ওপর নির্ভর করে না।

এতে SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 এবং কনস্ট্যান্ট-টাইম তুলনা অন্তর্ভুক্ত রয়েছে, যা PostgreSQL-এর SCRAM-SHA-256 / MD5 অথেন্টিকেশন ও ডাইজেস্ট এনকোডিংয়ের চাহিদা পূরণ করে; Native প্ল্যাটফর্মে র‍্যান্ডম বাইট পড়ে সিস্টেমের এনট্রপি সোর্স থেকে ডেটা নেওয়া হয়, আর Cloudflare Workers-এর মতো Wasm-GC হোস্ট পরিবেশে হুকের মাধ্যমে হোস্টের র‍্যান্ডম সোর্স ইনজেক্ট করা যায়।

## ব্যবহারের উদাহরণ

`moon.pkg`-এ এটি ইমপোর্ট করুন:

```moonbit
import {
  "anydb/api/crypto",
}
```

মেসেজ ডাইজেস্ট গণনা, কী ডেরাইভেশন এবং কনস্ট্যান্ট-টাইম যাচাই করুন:

```moonbit
// SHA-256 ও HMAC-SHA256 ডাইজেস্ট গণনা করুন
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// SCRAM-SHA-256 নিয়ম অনুযায়ী PBKDF2 কী ডেরাইভেশন সম্পন্ন করুন
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// কনস্ট্যান্ট-টাইম তুলনা ব্যবহার করে টাইমিং-ভিত্তিক সাইড-চ্যানেল এড়িয়ে চলুন
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

অপারেটিং সিস্টেমের র‍্যান্ডম ডিভাইসবিহীন পরিবেশে (যেমন Cloudflare Workers) স্টার্টআপের সময় হোস্টের র‍্যান্ডম সোর্স রেজিস্টার করুন:

```moonbit
// হোস্ট-প্রদত্ত ক্রিপ্টোগ্রাফিক-গ্রেড র‍্যান্ডম বাইট জেনারেটর ইনজেক্ট করুন
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## ইন্টারফেস বিবরণ

### ডাইজেস্ট ও অথেন্টিকেশন অ্যালগরিদম

- `sha256(data)` / `sha256_hex(data)`: SHA-256-এর বাইট বা হেক্সাডেসিম্যাল স্ট্রিং গণনা করে
- `sha1(data)` / `sha1_hex(data)`: SHA-1-এর বাইট বা হেক্সাডেসিম্যাল স্ট্রিং গণনা করে (যেমন স্ক্রিপ্ট ডাইজেস্ট যাচাই ও হ্যান্ডশেক গণনা)
- `hmac_sha256(key, msg)`: HMAC-SHA256 মেসেজ অথেন্টিকেশন কোড গণনা করে
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: PBKDF2-HMAC-SHA256 ডেরাইভড কী গণনা করে
- `md5(data)` / `md5_hex(data)`: MD5 ডাইজেস্ট গণনা করে, যা PostgreSQL-এর প্রচলিত MD5 অথেন্টিকেশনে ব্যবহৃত হয়
- `constant_time_eq(a, b)`: সমান দৈর্ঘ্যের বাইট স্লাইস কনস্ট্যান্ট-টাইমে তুলনা করে

### এনকোডিং ও নিরাপদ র‍্যান্ডমনেস

- `hex_encode(data)` / `hex_decode(str)`: ছোট অক্ষরে হেক্সাডেসিম্যাল এনকোডিং এবং কঠোরভাবে জোড়া দৈর্ঘ্যের ASCII হেক্সাডেসিম্যাল ডিকোডিং; বৈধ নয় এমন ফরম্যাট হলে `CryptoError` ফেলে
- `base64_encode(data)` / `base64_decode(str)`: মানক Base64 এনকোডিং ও ডিকোডিং; ফরম্যাট ত্রুটিপূর্ণ হলে `CryptoError` ফেলে
- `base64url_encode(data)` / `base64url_decode(str)`: প্যাডিংবিহীন URL-সুরক্ষিত Base64 (RFC 4648) এনকোডিং ও ডিকোডিং; শেষ বিটগুলো যাচাই করে এবং বৈ
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`：নিরাপদ র‍্যান্ডম বাইট পাওয়া, কাস্টম র‍্যান্ডম সোর্স হুক নিবন্ধন করা এবং বর্তমান পরিবেশে উপলব্ধ CSPRNG আছে কি না পরীক্ষা করা

সোর্স কোড ও ইউনিট টেস্টের জন্য [crypto](https://github.com/anydb-run/api/tree/main/crypto) দেখুন।
