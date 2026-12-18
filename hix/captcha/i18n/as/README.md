# hix/captcha

`hix` RPC ছাৰ্ভাৰৰ বাবে ক্লিক-ভিত্তিক কেপচা মিডলৱেৰ আৰু ৱায়াৰ প্ৰ'ট'ক'ল পেকেজিং।

HTTP ৰুটিং মিডলৱেৰ মাউণ্ট কৰাৰ পিছত ই স্বয়ংক্ৰিয়ভাৱে `POST /captcha` প্ৰশ্ন পঠিয়ায়, আৰু RPC প্ৰক্ৰিয়াকৰণ ফাংচনে `extract_captcha` কল কৰাৰ সময়ত বাল্ক অনুৰোধৰ এক্সটেণ্ডেড পে'ল'ডৰ পৰা ব্যৱহাৰকাৰীৰ ক্লিক ক'অৰ্ডিনেট ডিক'ড কৰে, অধঃস্তন যাচাই কল কৰে, আৰু ব্যৰ্থতা বা অনুপস্থিতি হ'লে স্বয়ংক্ৰিয়ভাৱে নতুন প্ৰশ্ন আৰু `Captcha` ষ্টেটাছ ফ্ৰেম পঠিয়ায়।

অধঃস্তন পাৰ্টিকল কেপচা ইঞ্জিনৰ বাবে [captcha](https://github.com/anydb-run/api/tree/main/captcha) চাওক, Valkey/Redis-ভিত্তিক ষ্টেটলেছ ছীড সঞ্চয়ৰ বাবে [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) চাওক।

## ব্যৱহাৰৰ উদাহৰণ

`moon.pkg`-ত অন্তৰ্ভুক্ত কৰক:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

কেপচা মিডলৱেৰ মাউণ্ট কৰি সুৰক্ষিত RPC এণ্ডপইণ্টত যাচাই নিষ্কাষণ কৰক:

```moonbit
// অধঃস্তন কেপচা ইনষ্টেন্স ইনিচিয়েলাইজ কৰি মিডলৱেৰ মাউণ্ট কৰক (ডিফ'ল্টত POST /captcha শুনে)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// মানৱ-যন্ত্ৰ যাচাইৰ প্ৰয়োজন থকা RPC ইণ্টাৰফেচৰ ভিতৰত এক্সট্ৰেক্টৰ কল কৰক
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## ইণ্টাৰফেচ বিৱৰণ

### মিডলৱেৰ আৰু এক্সট্ৰেক্টৰ

- `DEFAULT_CAPTCHA_PATH`: ডিফ'ল্ট চেলেঞ্জ-জেনেৰেচন ৰুট পাথ `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: ক্লিক উত্তৰৰ এক্সটেণ্ডেড পে'ল'ডৰ সৰ্বাধিক অনুমোদিত বাইট সংখ্যা
- `CaptchaLayer(cap, path?)`: `@srv.Layer` বাস্তৱায়ন কৰে, `POST <path>` আটকাই `icode`-এনক'ড কৰা চেলেঞ্জ ঘূৰাই দিয়ে আৰু `Cache-Control: no-store` ছেট কৰে, লগতে অধঃস্থ RPC-ৰ বাবে যাচাই বেকএণ্ড ইনজেক্ট কৰে
- `Captcha()`: কেপচা পাৰ হোৱা সূচক টাইপ
- `extract_captcha(ctx)`: `ctx.captcha_answer()`-ৰ পৰা ক্লিক উত্তৰ ডিক'ড কৰি যাচাই কৰে (একে বাচৰত কেৱল এবাৰহে যাচাই কৰে); তথ্য অনুপস্থিত বা যাচাই ব্যৰ্থ হ'লে নতুন চেলেঞ্জ সৃষ্টি কৰি এনক'ড কৰা পে'ল'ডযুক্ত `Status(Captcha, ...)` প্ৰেৰণ কৰে

### ৱায়াৰ প্ৰ'ট'ক'ল আৰু এনক'ডিং সহায়ক

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: নিৰ্দিষ্ট দৈৰ্ঘ্যৰ 16 বাইট কেপচা ছীড পেকেজিং টাইপ
- `WireKind` / `WireRound` / `WireChallenge`: ফ্ৰণ্টএণ্ডৰ `Captcha.hix`-ৰ সৈতে সামঞ্জস্যপূৰ্ণ চেলেঞ্জ ৱায়াৰ প্ৰ'ট'ক'ল ষ্ট্ৰাকচাৰ; `icode_encode()` আৰু `icode_decode(bytes, limit?)` সমৰ্থন কৰে
- `ClickAnswer`: ফ্ৰণ্টএণ্ডে প্ৰেৰণ কৰা উত্তৰৰ ষ্ট্ৰাকচাৰ, য'ত `seed` আৰু `clicks` ক'অৰ্ডিনেট এৰে থাকে
- `encode_challenge(ch)`: `@captcha.Challenge`-ক `WireChallenge`-লৈ ৰূপান্তৰ কৰি বাইটত এনক'ড কৰে
- `decode_click_answer(bytes)`: ক্লায়েণ্টৰ উত্তৰ ডিক'ড কৰি `(seed, Array[@captcha.Click])` ঘূৰাই দিয়ে
