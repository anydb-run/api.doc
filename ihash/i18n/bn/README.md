# ihash

AES-রাউন্ড ফাংশন এবং বহুস্তরীয় SIMD ট্রি-ফোল্ডিং-ভিত্তিক দ্রুতগতির হ্যাশ, XOF এবং জাম্পযোগ্য কী-স্ট্রিম লাইব্রেরি; আচরণ Rust-এর [ihash](https://github.com/u220/ihash) প্রোটোকলের সাথে সামঞ্জস্যপূর্ণ এবং প্রতিটি ব্যাকএন্ড টার্গেটে একই বিট-আউটপুট প্রদান করে।

Native টার্গেটে ARMv8 Crypto AES এবং x86_64 AVX-512 VAES / AES-NI ব্যবহার করা হয় (রানটাইম ডিসপ্যাচিং; স্কেলার ফলব্যাক হার্ডওয়্যার নির্দেশবিহীন প্রসেসরের সাথে সামঞ্জস্যপূর্ণ), Wasm টার্গেটে SIMD128 VPERM AES সক্রিয় করা হয়, এবং Wasm-GC ও JS টার্গেটে শূন্য-হিপ-অ্যালোকেশন T-Table AES চালায়। এটি বহুপ্রস্থ সামারি, `Hasher` ইনক্রিমেন্টাল হ্যাশিং এবং `seek` / `fork`-সমর্থিত `Stream` কী-স্ট্রিম রিডার প্রদান করে।

## ব্যবহারের উদাহরণ

`moon.pkg`-এ ইমপোর্ট করুন:

```moonbit
import {
  "anydb/api/ihash",
}
```

বিভিন্ন বিট-প্রস্থের সামারি গণনা, ইনক্রিমেন্টাল রাইটিং এবং নির্ণায়ক কী-স্ট্রিম ডেরিভেশন:

```moonbit
// একবারে ৬৪-বিট ও ২৫৬-বিট সামারি গণনা
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// বিভিন্ন স্কেলার ও বাইট স্লাইসের ইনক্রিমেন্টাল স্ট্রিমিং রাইট
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// র‍্যান্ডম সিক (seek) ও ফোরক (fork)-যোগ্য কী-স্ট্রিম তৈরি
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## ইন্টারফেস বিবরণ

### সামারি গণনা

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: শূন্য-কপি `BytesView` গ্রহণ করে এবং বিকল্পভাবে `seed` নির্ধারণ করে বিভিন্ন প্রস্থের লিটল-এন্ডিয়ান সামারি গণনা করে
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: `FixedArray[Byte]`-এর জন্য শূন্য-কপি সামারি ইন্টারফেস

### ইনক্রিমেন্টাল রাইটিং ও স্ট্রিমিং কী

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## পারফরম্যান্স মূল্যায়ন

${ ./bench.md }

মূল্যায়নের সোর্স কোড ও প্লটিং স্ক্রিপ্ট দেখুন [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench)।
