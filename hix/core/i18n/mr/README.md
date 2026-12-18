# hix/core

`hix` सर्व्हर-साइड RPC मुख्य रनटाइम, जे बॅच विनंत्यांचे डिकोडिंग, उप-कॉल्सचे समकालिक शेड्यूलिंग आणि पूर्णतेच्या क्रमानुसार प्रतिसाद फ्रेम्स स्ट्रीमिंगद्वारे परत लिहिण्यासाठी जबाबदार आहे.

प्रतिसाद-हेडर राइट बॅरियरद्वारे `Set-Cookie` आणि प्रतिसाद-हेडर लेखन समन्वयित करते; बॅच कॉन्टेक्स्ट कॅशद्वारे त्याच बॅचमधील ओळख, कॅप्चा कोड इत्यादींचे असिंक्रोनसपणे काढलेले परिणाम पुनर्वापर करते; तसेच क्लायंट कनेक्शन तुटल्यास किंवा टाइमआउट झाल्यास अपूर्ण कार्ये स्वयंचलितपणे रद्द करते.

ऑनलाइन संचार प्रोटोकॉलची व्याख्या [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) मध्ये आहे; HTTP सर्व्हिस बेस [http/srv](https://github.com/anydb-run/api/tree/main/http/srv) मध्ये आहे.

## वापराचे उदाहरण

`moon.pkg` मध्ये आयात करा:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

`RpcHandler` अंमलबजावणी करून ते HTTP सर्व्हिस म्हणून माउंट करा:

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
      // त्याच बॅचमधील अनेक कॉल्स एकाच एक्सट्रॅक्टर परिणामाचा वापर करतात
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // writes_head घोषित केल्यानंतर प्रतिसाद-हेडर आणि Cookie सुरक्षितपणे लिहिता येतात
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

// राउटरवर माउंट करा आणि बॅच-प्रोसेसिंग पॅरामीटर कॉन्फिगर करा
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## इंटरफेसचे स्पष्टीकरण

### सर्व्हिस शेड्यूलिंग आणि कॉन्फिगरेशन

- `RpcHandler`: सर्व्हर-एंड पॉइंट वितरणाचे वैशिष्ट्य; यात `func_meta(func_id)` आणि असिंक्रोनस `call(ctx, func_id, call_id, arg, tx)` समाविष्ट आहे.
- `FuncMeta`: फंक्शनचे स्थिर शेड्यूलिंग मेटाडेटा; यात `is_stream`, `writes_head` आणि `name` फील्ड्स असून `FuncMeta::default()` वापरून डिफॉल्ट मूल्ये तयार करता येतात.
- `RpcConfig`: बॅच मर्यादा आणि टाइमआउट कॉन्फिगरेशन; यात `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` आणि `head_barrier_timeout_ms` समाविष्ट आहेत.
- `RpcConfig::max_raw_len()`: मेटाडेटा ओव्हरहेडसह विनंती-बॉडीची कमाल बाइट मर्यादा मोजते.
- `RpcService(handler, cfg?)`: `RpcHandler` ला `@srv.Service` म्हणून पॅकेज करते; `PUT` बॅच विनंत्या स्वीकारून फ्रेम्स स्ट्रीमिंगद्वारे परत करते.
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: प्रतिसाद-हेडर राइट बॅरियरसाठीचा डिफॉल्ट प्रतीक्षा टाइमआउट (मिलिसेकंदांत).

### बॅच कॉन्टेक्स्ट आणि एक्सट्रॅक्टर

- `Ctx(req, extra_li?, resp_headers?)`: एका HTTP बॅच विनंतीसाठी सामायिक केलेला कार्यान्वयन कॉन्टेक्स्ट.
- `Ctx::extract(key, loader)`: टाइपयुक्त की `ExtKey[T]` नुसार त्याच बॅचमध्ये `loader` फक्त एकदा चालवून परिणाम किंवा त्रुटी कॅश करते.
- `ExtKey()`: जागतिकरीत्या अद्वितीय बॅच-एक्सट्रॅक्टर टाइप की आवंटित करते.
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: अंतर्निहित विनंती-हेडर, डोमेन, विश्लेषित क्लायंट IP, विनंती गुणधर्म आणि पर्यावरण चले वाचते.
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: टाइप-बाइटनुसार बॅच एक्सटेंशन पेलोड किंवा कॅप्चा उत्तर वाचते.
- `Ctx::resp_headers()`: राइट बॅरियर मुक्त झाल्यानंतर पाठवले जाणारे प्रतिसाद-हेडर संच मिळवते.
- `ClientIp` / `extract_client_ip(ctx)`: `@mw.RealIp` किंवा समोरच्या पत्त्याच्या विश्लेषणाद्वारे क्लायंट IP काढते; `to_string()` वापरून स्ट्रिंगमध्ये रूपांतरित करते.
- `SetHeader(ctx)`: प्रतिसाद-हेडर लिहिण्यासाठी `set(name, value)` आणि `append(name, value)` उपलब्ध करून देते.
- `SetCookie(ctx)`: `Set-Cookie` लिहिण्यासाठी `set(attr)`, `set_max(name, value, domain?)` आणि `del(name, domain?)` उपलब्ध करून देते.

### प्रतिसाद फ्रेम्स आणि स्ट्रीमिंग पाठवणे

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: यशस्वी स्थितीची फ्रेम आणि `icode` कोडित परतावा मूल्य पाठवते.
- `FrameTx::send_err(err)`: व्यावसायिक त्रुटीची फ्रेम आणि `icode` कोडित त्रुटी मूल्य पाठवते.
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: निर्दिष्ट प्रोटोकॉल-स्थितीची फ्रेम पाठवते आणि राइट बॅरियर स्वयंचलितपणे मुक्त करते.
- `FrameTx::release_head()` / `FrameTx::is_closed()`: राइट बॅरियर मॅन्युअलपणे मुक्त करते किंवा क्लायंट कनेक्शन तुटला आहे का ते तपासते.
- `StreamTx(tx)`: `FrameTx` चे सर्व्हर-साइड स्ट्रीमिंग सेंडर म्हणून पॅकेज करते; `send(item)`, `send_raw(payload)` आणि `is_closed()` उपलब्ध करून देते.
- `StatusError`: एक्सट्रॅक्टर किंवा सहाय्यक लॉजिकद्वारे फेकलेली स्थिती-संबंधित अपवाद; यात `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` आणि `message()` समाविष्ट आहेत.
