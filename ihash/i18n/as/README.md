# ihash

AES ৰাউণ্ড ফাংচন আৰু বহুস্তৰ SIMD ট্ৰী-ফোল্ডিংৰ ওপৰত নিৰ্মিত উচ্চগতিৰ হেছ, XOF আৰু জাম্পযোগ্য কী-ষ্ট্ৰীম লাইব্ৰেৰি; Rust-ৰ [ihash](https://github.com/u220/ihash) প্ৰ'ট'কলৰ সৈতে আচৰণগতভাৱে সামঞ্জস্যপূৰ্ণ, প্ৰতিটো বেকএণ্ড লক্ষ্যত আউটপুট বিট একে।

Native লক্ষ্যে ARMv8 Crypto AES আৰু x86_64 AVX-512 VAES / AES-NI ব্যৱহাৰ কৰে (ৰানটাইমত বিতৰণ; স্কেলাৰ ফলৱাৰ্ডে হাৰ্ডৱেৰ নিৰ্দেশবিহীন প্ৰচেছৰৰ সৈতে সামঞ্জস্য ৰাখে), Wasm লক্ষ্যত SIMD128 VPERM AES সক্ৰিয় কৰা হয়, Wasm-GC আৰু JS লক্ষ্যত শূন্য-হীপ-এল'কেচন T-Table AES চলায়; বহুপ্ৰস্থ সমাৰোহ, `Hasher` ইনক্ৰিমেণ্টেল হেছিং আৰু `seek` / `fork` সমৰ্থনকাৰী `Stream` কী-ষ্ট্ৰীম ৰিডাৰ প্ৰদান কৰে।

## ব্যৱহাৰৰ উদাহৰণ

`moon.pkg`-ত অন্তৰ্ভুক্ত কৰক:

```moonbit
import {
  "anydb/api/ihash",
}
```

বিভিন্ন বিট-প্ৰস্থৰ সমাৰোহ গণনা, ইনক্ৰিমেণ্টেল লিখনি আৰু নিৰ্ধাৰিত কী-ষ্ট্ৰীম উৎপাদন:

```moonbit
// একেবাৰে 64-বিট আৰু 256-বিট সমাৰোহ গণনা কৰক
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// বিভিন্ন স্কেলাৰ আৰু বাইট-স্লাইচ ইনক্ৰিমেণ্টেলভাৱে ষ্ট্ৰীম কৰি লিখক
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// যাদৃচ্ছিকভাৱে অৱস্থান নিৰ্ধাৰণ (seek) আৰু শাখা সৃষ্টি (fork) কৰিব পৰা কী-ষ্ট্ৰীম সৃষ্টি কৰক
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## ইণ্টাৰফেইচ বিৱৰণ

### সমাৰোহ গণনা

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`：জিৰো-কপি `BytesView` গ্ৰহণ কৰে আৰু বৈকল্পিকভাৱে `seed` নিৰ্দিষ্ট কৰিব পাৰে, বিভিন্ন-প্ৰস্থৰ লিটল-এণ্ডিয়ান সমাৰোহ গণনা কৰে
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`：`FixedArray[Byte]`-ৰ বাবে জিৰো-কপি সমাৰোহ ইণ্টাৰফেইচ

### ইনক্ৰিমেণ্টেল লেখনি আৰু ষ্ট্ৰীম কী

- `Hasher`：`Hasher(seed?)`、`reset()`、`write_byte`、`write_uint16`、`write_uint32`、`write_uint64`、`write_uint128`、`update(view)`、`finalize`、`finalize_uint128`
- `Stream`：`Stream(data, seed?)`、`from_root(root)`、`root()`、`position()`、`seek(pos)`、`fork(label)`、`fill(dst, offset?, length?)`、`fill_uint64(dst, offset?, length?)`、`xor_in_place(buf, offset?, length?)`、`next_uint64()`

## কাৰ্যক্ষমতা মূল্যায়ন

${ ./bench.md }

মূল্যায়নৰ চ'ৰ্স ক'ড আৰু চাৰ্ট-তৈয়াৰী স্ক্ৰিপ্ট [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench)-ত চাওক।
