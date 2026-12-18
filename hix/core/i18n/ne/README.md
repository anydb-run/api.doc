# hix/core

`hix` सर्भर-साइड RPC को मुख्य रनटाइम, जुन ब्याच अनुरोध डिकोड गर्ने, उप-कलहरू समानान्तर शेड्युल गर्ने र पूरा हुने क्रमअनुसार प्रतिक्रिया फ्रेम स्ट्रिम लेख्ने जिम्मेवारी राख्छ।

प्रतिक्रिया हेडर राइट ब्यारियरमार्फत `Set-Cookie` र प्रतिक्रिया हेडर लेखन समन्वय गर्छ, ब्याच सन्दर्भ क्यासमार्फत उसै ब्याचभित्र पहिचान, प्रमाणीकरण कोड आदिका एसिङ्क्रोनस निष्कर्षण परिणाम पुनःप्रयोग गर्छ, र क्लाइन्ट डिस्कनेक वा टाइमआउट हुँदा अझै पूरा नभएका कार्यहरू स्वतः रद्द गर्छ।

अनलाइन सञ्चार प्रोटोकलको परिभाषा [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) मा र HTTP सर्भर आधार [http/srv](https://github.com/anydb-run/api/tree/main/http/srv) मा हेर्नुहोस्।

## प्रयोग उदाहरण

`moon.pkg` मा आयात गर्नुहोस्:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

`RpcHandler` कार्यान्वयन गरी HTTP सर्भरका रूपमा माउन्ट गर्नुहोस्:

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
      // उसै ब्याचभित्रका धेरै कलले एउटै निष्कर्षणकर्ताको परिणाम साझा गर्छन्
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // `writes_head` घोषणा गरेपछि प्रतिक्रिया हेडर र Cookie सुरक्षित रूपमा लेख्न सकिन्छ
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

// राउटरमा माउन्ट गरी ब्याचिङ प्यारामिटरहरू कन्फिगर गर्नुहोस्
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## इन्टरफेस विवरण

### सर्भर शेड्युलिङ र कन्फिगरेसन

- `RpcHandler`: सर्भर-एन्डपोइन्ट वितरणको विशेषता, जसमा `func_meta(func_id)` र एसिङ्क्रोनस `call(ctx, func_id, call_id, arg, tx)` समावेश छ
- `FuncMeta`: फलनको स्थिर शेड्युलिङ मेटाडेटा, जसमा `is_stream`, `writes_head` र `name` फिल्ड छन्; डिफल्ट मान `FuncMeta::default()` द्वारा बनाउन सकिन्छ
- `RpcConfig`: ब्याच सीमा र टाइमआउट कन्फिगरेसन, जसमा `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` र `head_barrier_timeout_ms` समावेश छन्
- `RpcConfig::max_raw_len()`: मेटाडेटा ओभरहेडसहितको अनुरोध बडीको बाइट सीमा गणना गर्छ
- `RpcService(handler, cfg?)`: `RpcHandler` लाई `@srv.Service` का रूपमा प्याकेज गर्छ, `PUT` ब्याच अनुरोध स्वीकार्छ र फ्रेम स्ट्रिम गरेर फर्काउँछ
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: प्रतिक्रिया हेडर राइट ब्यारियरको डिफल्ट प्रतीक्षा टाइमआउट मिलिसेकेन्ड

### ब्याच सन्दर्भ र निष्कर्षणकर्ता

- `Ctx(req, extra_li?, resp_headers?)`: एउटा HTTP ब्याच अनुरोधका लागि साझा कार्यान्वयन सन्दर्भ
- `Ctx::extract(key, loader)`: टाइप-सूचीत कुञ्जी `ExtKey[T]` अनुसार उसै ब्याचभित्र `loader` लाई केवल एकपटक चलाएर परिणाम वा त्रुटि क्यास गर्छ
- `ExtKey()`: विश्वव्यापी रूपमा अद्वितीय ब्याच निष्कर्षणकर्ता टाइप कुञ्जी आवंटन गर्छ
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: आधारभूत अनुरोध हेडर, डोमेन, विश्लेषित क्लाइन्ट IP, अनुरोध गुणहरू र वातावरण चरहरू पढ्छ
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: टाइप बाइटअनुसार ब्याच एक्स्ट्रा पेलोड वा क्याप्चा उत्तर पढ्छ
- `Ctx::resp_headers()`: राइट ब्यारियर खुलेपछि पठाइने प्रतिक्रिया हेडरहरूको समुच्चय प्राप्त गर्छ
- `ClientIp` / `extract_client_ip(ctx)`: `@mw.RealIp` वा पियर ठेगाना विश्लेषणद्वारा प्राप्त क्लाइन्ट IP निष्कर्षण गर्छ, `to_string()` द्वारा स्ट्रिङमा रूपान्तरण गर्छ
- `SetHeader(ctx)`: प्रतिक्रिया हेडर लेख्न `set(name, value)` र `append(name, value)` उपलब्ध गराउँछ
- `SetCookie(ctx)`: `Set-Cookie` लेख्न `set(attr)`, `set_max(name, value, domain?)` र `del(name, domain?)` उपलब्ध गराउँछ

### प्रतिक्रिया फ्रेम र स्ट्रिमिङ पठाइ

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: सफल अवस्थाको फ्रेम र `icode` कोडित प्रतिफल पठाउँछ
- `FrameTx::send_err(err)`: व्यावसायिक त्रुटिको फ्रेम र `icode` कोडित त्रुटि मान पठाउँछ
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: निर्दिष्ट प्रोटोकल अवस्था फ्रेम पठाएर राइट ब्यारियर स्वतः रिलिज गर्छ
- `FrameTx::release_head()` / `FrameTx::is_closed()`: राइट ब्यारियर म्यानुअल रूपमा रिलिज गर्छ वा क्लाइन्ट डिस्कनेक भएको पत्ता लगाउँछ
- `StreamTx(tx)`: `FrameTx` लाई प्याकेज गर्ने सर्भर-साइड स्ट्रिमिङ पठाइकर्ता, जसले `send(item)`, `send_raw(payload)` र `is_closed()` उपलब्ध गराउँछ
- `StatusError`: निष्कर्षणकर्ता वा सहायक लजिकद्वारा फ्याँकिने अवस्थागत अपवाद, जसमा `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` र `message()` समावेश छन्
