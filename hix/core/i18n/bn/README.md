# hix/core

`hix` সার্ভার-সাইড RPC-এর মূল রানটাইম, যা ব্যাচ অনুরোধ ডিকোড, সমান্তরাল উপ-কল শিডিউল এবং সম্পন্ন হওয়ার ক্রমে প্রতিক্রিয়া ফ্রেম স্ট্রিম করে লেখার দায়িত্ব পালন করে।

প্রতিক্রিয়া হেডার রাইট ব্যারিয়ারের মাধ্যমে `Set-Cookie` ও প্রতিক্রিয়া হেডার লেখার সমন্বয় করা হয়; ব্যাচ-কনটেক্সট ক্যাশের মাধ্যমে একই ব্যাচের অভ্যন্তরীণ অ্যাথেনটিকেশন, ক্যাপচা ইত্যাদির অ্যাসিঙ্ক্রোনাস নিষ্কাশন ফলাফল পুনঃব্যবহার করা হয়; এবং ক্লায়েন্ট সংযোগ ছিন্ন বা টাইমআউট হলে অসম্পূর্ণ কাজগুলো স্বয়ংক্রিয়ভাবে বাতিল করা হয়।

অনলাইন যোগাযোগ প্রোটোকলের সংজ্ঞা দেখুন [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), HTTP সার্ভার বেস দেখুন [http/srv](https://github.com/anydb-run/api/tree/main/http/srv)।

## ব্যবহারের উদাহরণ

`moon.pkg`-এ ইমপোর্ট করুন:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

`RpcHandler` বাস্তবায়ন করে এটিকে HTTP সার্ভিস হিসেবে মাউন্ট করুন:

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
      // একই ব্যাচে একাধিকবার কল করলে একই এক্সট্র্যাক্টর ফলাফল শেয়ার করা হয়
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // writes_head ঘোষণা করার পর প্রতিক্রিয়া হেডার ও Cookie নিরাপদে লেখা যায়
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

// রাউটারে মাউন্ট করে ব্যাচ প্রসেসিং প্যারামিটার কনফিগার করুন
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## ইন্টারফেস বিবরণ

### সার্ভিস শিডিউলিং ও কনফিগারেশন

- `RpcHandler`: সার্ভার-এন্ডপয়েন্ট ডিসপ্যাচিং ট্রেট, যার মধ্যে রয়েছে `func_meta(func_id)` এবং অ্যাসিঙ্ক্রোনাস `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: ফাংশনের স্ট্যাটিক শিডিউলিং মেটাডেটা, যার মধ্যে `is_stream`, `writes_head` এবং `name` ফিল্ড রয়েছে; ডিফল্ট মান তৈরি করতে `FuncMeta::default()` ব্যবহার করা যায়
- `RpcConfig`: ব্যাচ সীমা ও টাইমআউট কনফিগারেশন, যার মধ্যে রয়েছে `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` এবং `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: মেটাডেটা ওভারহেডসহ অনুরোধ বডির বাইটের সর্বোচ্চ সীমা গণনা করে
- `RpcService(handler, cfg?)`: `RpcHandler`-কে `@srv.Service` হিসেবে র‍্যাপ করে; `PUT` ব্যাচ অনুরোধ গ্রহণ করে এবং স্ট্রিম করে ফ্রেম ফেরত পাঠায়
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: প্রতিক্রিয়া হেডার রাইট ব্যারিয়ারের ডিফল্ট অপেক্ষা টাইমআউট (মিলিসেকেন্ড)

### ব্যাচ কনটেক্সট ও এক্সট্র্যাক্টর

- `Ctx(req, extra_li?, resp_headers?)`: একটি HTTP ব্যাচ অনুরোধে শেয়ারকৃত এক্সিকিউশন কনটেক্সট
- `Ctx::extract(key, loader)`: টাইপেড কী `ExtKey[T]` অনুযায়ী একই ব্যাচে `loader` কেবল একবার চালিয়ে ফলাফল বা ত্রুটি ক্যাশ করে
- `ExtKey()`: গ্লোব্যালি ইউনিক ব্যাচ এক্সট্র্যাক্টর টাইপ কী বরাদ্দ করে
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: নিম্নমাত্রার অনুরোধ হেডার, হোস্টনেম, বিশ্লেষিত ক্লায়েন্ট IP, অনুরোধের অ্যাট্রিবিউট এবং পরিবেশ চলক পড়ে
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: টাইপ-বাইট অনুযায়ী ব্যাচ এক্সটেনশন পেলোড বা ক্যাপচা উত্তর পড়ে
- `Ctx::resp_headers()`: রাইট ব্যারিয়ার মুক্ত হওয়ার পর পাঠানো হবে এমন প্রতিক্রিয়া হেডারের সেট পায়
- `ClientIp` / `extract_client_ip(ctx)`: `@mw.RealIp` বা পিয়ার অ্যাড্রেস বিশ্লেষণের মাধ্যমে ক্লায়েন্ট IP নিষ্কাশন করে; `to_string()` দিয়ে স্ট্রিংয়ে রূপান্তর করে
- `SetHeader(ctx)`: প্রতিক্রিয়া হেডার লেখার জন্য `set(name, value)` এবং `append(name, value)` প্রদান করে
- `SetCookie(ctx)`: `Set-Cookie` লেখার জন্য `set(attr)`, `set_max(name, value, domain?)` এবং `del(name, domain?)` প্রদান করে

### প্রতিক্রিয়া ফ্রেম ও স্ট্রিমিং সেন্ড

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: সফল স্ট্যাটাস ফ্রেম এবং `icode`-এনকোডেড রিটার্ন ভ্যালু পাঠায়
- `FrameTx::send_err(err)`: বিজনেস এরর ফ্রেম এবং `icode`-এনকোডেড এরর ভ্যালু পাঠায়
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: নির্দিষ্ট প্রোটোকল স্ট্যাটাস ফ্রেম পাঠায় এবং স্বয়ংক্রিয়ভাবে রাইট ব্যারিয়ার মুক্ত করে
- `FrameTx::release_head()` / `FrameTx::is_closed()`: ম্যানুয়ালি রাইট ব্যারিয়ার মুক্ত করে অথবা ক্লায়েন্ট সংযোগ ছিন্ন হয়েছে কি না পরীক্ষা করে
- `StreamTx(tx)`: `FrameTx` র‍্যাপ করে সার্ভার-সাইড স্ট্রিমিং সেন্ডার; এটি `send(item)`, `send_raw(payload)` এবং `is_closed()` প্রদান করে
- `StatusError`: এক্সট্র্যাক্টর বা সহায়ক লজিক থেকে উত্থাপিত স্ট্যাটাস এক্সেনশন; এর মধ্যে রয়েছে `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` এবং `message()`
