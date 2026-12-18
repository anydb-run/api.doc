# hix/core

`hix` ছেৰ্ভাৰ-পক্ষৰ RPC মূল ৰানটাইমে বেচ ৰিকুৱেষ্ট ডিক’ড কৰা, উপ-কল সমান্তৰালভাৱে ছিডিউল কৰা আৰু সম্পূৰ্ণ হোৱাৰ ক্ৰম অনুসৰি ষ্ট্ৰীম কৰি ৰেসপন্স ফ্ৰেম উভতি লিখাৰ দায়িত্ব পালন কৰে।

ৰেসপন্স হেডাৰ ৰাইট বেৰিয়াৰৰ জৰিয়তে `Set-Cookie` আৰু ৰেসপন্স হেডাৰ লিখাৰ সমন্বয় কৰে; বেচ কন্টেক্স্ট কেছত একে বেচৰ ভিতৰৰ অভিয়ন্নতা, ভেৰিফিকেচন ক’ড আদি এছিংক্ৰনাছভাৱে নিষ্কাশন কৰা ফলাফল পুনৰ ব্যৱহাৰ কৰে, আৰু ক্লায়েণ্ট সংযোগ বিচ্ছেদ কৰিলে বা টাইমআউট হ’লে অসম্পূৰ্ণ কাৰ্যবোৰ স্বয়ংক্ৰিয়ভাৱে বাতিল কৰে।

অনলাইন যোগাযোগ প্ৰ’ট’ক’লৰ সংজ্ঞা [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire)-ত আৰু HTTP ছেৰ্ভাৰৰ ভেটি [http/srv](https://github.com/anydb-run/api/tree/main/http/srv)-ত দেখা যায়।

## ব্যৱহাৰৰ উদাহৰণ

`moon.pkg`-ত ইম্প’ৰ্ট কৰক:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

`RpcHandler` বাস্তৱায়ন কৰি HTTP ছেৰ্ভাৰ হিচাপে মাউণ্ট কৰক:

```moonbit
priv struct MyApi {
  ext_user : @core.ExtKey[String]
}

impl @core.RpcHandler for MyApi with fn func_meta(_self, func_id) {
  match func_id {
    1U => { is_stream: false, writes_head: false, name: "echo", }
    2U => { is_stream: false, writes_head: true, name: "signin", }
    3U => { is_stream: true, writes_head: false, name: "ticks", }
    _ => @core.FuncMeta::default()
  }
}

impl @core.RpcHandler for MyApi with fn call(self, ctx, func_id, _call_id, arg, tx) {
  match func_id {
    1U => {
      // একে বেচৰ ভিতৰত একাধিকবাৰ কলে একে নিষ্কাশকৰ ফলাফল ভাগ কৰে
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // writes_head ঘোষণা কৰাৰ পিছত ৰেসপন্স হেডাৰ আৰু Cookie সুৰক্ষিতভাৱে লিখিব পাৰি
      @core.SetCookie(ctx).set_max("sid", "tok")
      @core.SetHeader(ctx).set("X-Role", "member")
      tx.send_ok("ok")
    }
    3U => {
      let stx : @core.StreamTx[UInt32] = @core.StreamTx(tx)
      for i in 0U..<5U {
        if !stx.send(i) {
          break
        }
      }
      tx.send_status(StreamEnd)
    }
    _ => tx.send_status(MissFunc)
  }
}

// ৰাউটাৰত মাউণ্ট কৰি বেচ প্ৰচেছিং পেৰামিটাৰ কনফিগাৰ কৰক
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## ইণ্টাৰফেচৰ ব্যাখ্যা

### ছেৰ্ভাৰ ছিডিউলিং আৰু কনফিগাৰেচন

- `RpcHandler`: ছেৰ্ভাৰ এণ্ডপইণ্ট ডিছপাচৰ বৈশিষ্ট্য; ইয়াত `func_meta(func_id)` আৰু এছিংক্ৰনাছ `call(ctx, func_id, call_id, arg, tx)` অন্তৰ্ভুক্ত।
- `FuncMeta`: ফাংচনৰ ষ্টেটিক ছিডিউলিং মেটাডেটা; ইয়াত `is_stream`, `writes_head` আৰু `name` ফিল্ড থাকে, আৰু `FuncMeta::default()` ব্যৱহাৰ কৰি ডিফ’ল্ট মান নিৰ্মাণ কৰিব পাৰি।
- `RpcConfig`: বেচ সীমা আৰু টাইমআউট কনফিগাৰেচন; ইয়াত `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` আৰু `head_barrier_timeout_ms` অন্তৰ্ভুক্ত।
- `RpcConfig::max_raw_len()`: মেটাডেটাৰ অতিৰিক্ত খৰচসহ ৰিকুৱেষ্ট বডিৰ বাইটৰ সৰ্বোচ্চ সীমা গণনা কৰে।
- `RpcService(handler, cfg?)`: `RpcHandler`-ক `@srv.Service` হিচাপে ৰেপ কৰে; ই `PUT` বেচ ৰিকুৱেষ্ট গ্ৰহণ কৰি ষ্ট্ৰীম কৰি ফ্ৰেম উভতি দিয়ে।
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: ৰেসপন্স হেডাৰ লিখাৰ বেৰিয়াৰৰ ডিফ’ল্ট অপেক্ষা টাইমআউট মিলিছেকেণ্ড।

### বেচ কন্টেক্স্ট আৰু এক্সট্ৰেক্টৰ

- `Ctx(req, extra_li?, resp_headers?)`: এটা HTTP বেচ ৰিকুৱেষ্টৰ বাবে শ্বেয়াৰ কৰা এক্সিকিউচন কন্টেক্স্ট।
- `Ctx::extract(key, loader)`: টাইপযুক্ত কী `ExtKey[T]` অনুসৰি একে বেচৰ ভিতৰত `loader` কেৱল এবাৰ কাৰ্যকৰী কৰি ফলাফল বা ত্ৰুটি কেছ কৰে।
- `ExtKey()`: বিশ্বজুৰি অনন্য বেচ এক্সট্ৰেক্টৰ টাইপ কী বণ্টন কৰে।
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: অন্তৰ্নিহিত ৰিকুৱেষ্ট হেডাৰ, ড’মেইন, বিশ্লেষণ কৰা ক্লায়েণ্ট IP, ৰিকুৱেষ্ট এট্ৰিবিউট আৰু এনভাৰনমেণ্ট ভেৰিয়েবল পঢ়ে।
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: টাইপ-বাইট অনুসৰি বেচ এক্সটেণচন পেল’ড বা ভেৰিফিকেচন ক’ডৰ উত্তৰ পঢ়ে।
- `Ctx::resp_headers()`: ৰাইট বেৰিয়াৰ মুক্ত হোৱাৰ পিছত প্ৰেৰণ কৰা ৰেসপন্স হেডাৰৰ সমষ্টি পায়।
- `ClientIp` / `extract_client_ip(ctx)`: `@mw.RealIp` বা পিয়াৰ এড্ৰেছ বিশ্লেষণৰ জৰিয়তে ক্লায়েণ্ট IP নিষ্কাশন কৰে; `to_string()`-এ ইয়াক ষ্ট্ৰিংলৈ ৰূপান্তৰ কৰে।
- `SetHeader(ctx)`: ৰেসপন্স হেডাৰ লিখিবলৈ `set(name, value)` আৰু `append(name, value)` প্ৰদান কৰে।
- `SetCookie(ctx)`: `Set-Cookie` লিখিবলৈ `set(attr)`, `set_max(name, value, domain?)` আৰু `del(name, domain?)` প্ৰদান কৰে।

### ৰেসপন্স ফ্ৰেম আৰু ষ্ট্ৰীমিং প্ৰেৰণ

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: সফল ষ্টেটাছ ফ্ৰেম আৰু `icode`-এনক’ড কৰা ৰিটাৰ্ন ভেলু প্ৰেৰণ কৰে।
- `FrameTx::send_err(err)`: বিজনেছ ত্ৰুটিৰ ফ্ৰেম আৰু `icode`-এনক’ড কৰা ত্ৰুটি মান প্ৰেৰণ কৰে।
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: নিৰ্দিষ্ট প্ৰ’ট’ক’ল ষ্টেটাছ ফ্ৰেম প্ৰেৰণ কৰি স্বয়ংক্ৰিয়ভাৱে ৰাইট বেৰিয়াৰ মুক্ত কৰে।
- `FrameTx::release_head()` / `FrameTx::is_closed()`: ৰাইট বেৰিয়াৰ হস্তচালিতভাৱে মুক্ত কৰে বা ক্লায়েণ্টৰ সংযোগ বিচ্ছেদ হৈছে নে নাই পৰীক্ষা কৰে।
- `StreamTx(tx)`: `FrameTx`-ক ৰেপ কৰা ছেৰ্ভাৰ-পক্ষৰ ষ্ট্ৰীমিং সেন্ডাৰ; ই `send(item)`, `send_raw(payload)` আৰু `is_closed()` প্ৰদান কৰে।
- `StatusError`: এক্সট্ৰেক্টৰ বা সহায়ক লজিকে পেলোৱা ষ্টেটাছ এক্সেপচন; ইয়াত `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` আৰু `message()` অন্তৰ্ভুক্ত।
