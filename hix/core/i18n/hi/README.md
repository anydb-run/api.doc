# hix/core

`hix` सर्वर-साइड RPC कोर रनटाइम, जो बैच अनुरोधों को डिकोड करने, सब-कॉल्स की समवर्ती शेड्यूलिंग और पूर्णता क्रम में प्रतिक्रिया फ्रेमों को स्ट्रीम करके वापस लिखने के लिए जिम्मेदार है।

प्रतिक्रिया हेडर राइट बैरियर के माध्यम से `Set-Cookie` और प्रतिक्रिया हेडर लेखन का समन्वय करता है, समान बैच के भीतर पहचान, सत्यापन कोड आदि के असिंक्रोनस रूप से निकाले गए परिणामों के पुनः उपयोग के लिए बैच संदर्भ कैश का उपयोग करता है, और क्लाइंट के डिस्कनेक्ट होने या टाइमआउट पर अधूरे कार्यों को स्वचालित रूप से रद्द कर देता है।

ऑनलाइन संचार प्रोटोकॉल परिभाषा के लिए [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) देखें, HTTP सर्विस बेस के लिए [http/srv](https://github.com/anydb-run/api/tree/main/http/srv) देखें।

## उपयोग का उदाहरण

`moon.pkg` में आयात करें:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

`RpcHandler` को लागू करें और इसे HTTP सर्विस के रूप में माउंट करें:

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
      // समान बैच के भीतर कई कॉल एक ही एक्सट्रैक्टर परिणाम साझा करते हैं
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // writes_head घोषित करने के बाद प्रतिक्रिया हेडर और Cookie को सुरक्षित रूप से लिखा जा सकता है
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

// राउटर पर माउंट करें और बैचिंग पैरामीटर कॉन्फ़िगर करें
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## इंटरफ़ेस विवरण

### सर्विस शेड्यूलिंग और कॉन्फ़िगरेशन

- `RpcHandler`: सर्वर एंडपॉइंट वितरण ट्रेट, जिसमें `func_meta(func_id)` और असिंक्रोनस `call(ctx, func_id, call_id, arg, tx)` शामिल है
- `FuncMeta`: फ़ंक्शन का स्थिर शेड्यूलिंग मेटाडेटा, जिसमें `is_stream`, `writes_head` और `name` फ़ील्ड हैं, डिफ़ॉल्ट मान बनाने के लिए `FuncMeta::default()` का उपयोग किया जा सकता है
- `RpcConfig`: बैचिंग सीमा और टाइमआउट कॉन्फ़िगरेशन, जिसमें `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` और `head_barrier_timeout_ms` शामिल हैं
- `RpcConfig::max_raw_len()`: मेटाडेटा ओवरहेड सहित अनुरोध बॉडी की बाइट सीमा की गणना करता है
- `RpcService(handler, cfg?)`: `RpcHandler` को `@srv.Service` के रूप में लपेटता है, `PUT` बैच अनुरोध प्राप्त करता है और स्ट्रीम करके फ्रेम वापस करता है
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: प्रतिक्रिया हेडर राइट बैरियर के लिए डिफ़ॉल्ट प्रतीक्षा टाइमआउट (मिलीसेकंड)

### बैच संदर्भ और एक्सट्रैक्टर

- `Ctx(req, extra_li?, resp_headers?)`: एक HTTP बैच अनुरोध के लिए साझा निष्पादन संदर्भ
- `Ctx::extract(key, loader)`: टाइपाइज़्ड कुंजी `ExtKey[T]` के अनुसार समान बैच में `loader` को केवल एक बार निष्पादित करता है और परिणाम या त्रुटि को कैश करता है
- `ExtKey()`: वैश्विक रूप से अद्वितीय बैच एक्सट्रैक्टर टाइप कुंजी आवंटित करता है
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: अंतर्निहित अनुरोध हेडर, डोमेन नाम, पार्स किए गए क्लाइंट IP, अनुरोध गुण और पर्यावरण चर पढ़ता है
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: टाइप बाइट्स के अनुसार बैच एक्सटेंशन पेलोड या कैप्चा उत्तर पढ़ता है
- `Ctx::resp_headers()`: उन प्रतिक्रिया हेडरों का सेट प्राप्त करता है जिन्हें राइट बैरियर रिलीज़ होने के बाद भेजा जाएगा
- `ClientIp` / `extract_client_ip(ctx)`: `@mw.RealIp` या पीयर पते के विश्लेषण से क्लाइंट IP निकालता है, `to_string()` स्ट्रिंग में बदलता है
- `SetHeader(ctx)`: प्रतिक्रिया हेडर लिखने के लिए `set(name, value)` और `append(name, value)` प्रदान करता है
- `SetCookie(ctx)`: `Set-Cookie` लिखने के लिए `set(attr)`, `set_max(name, value, domain?)` और `del(name, domain?)` प्रदान करता है

### प्रतिक्रिया फ्रेम और स्ट्रीमिंग ट्रांसमिशन

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: सफलता स्थिति फ्रेम और `icode` कोडित रिटर्न वैल्यू भेजता है
- `FrameTx::send_err(err)`: बिज़नेस एरर फ्रेम और `icode` कोडित एरर वैल्यू भेजता है
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: निर्दिष्ट प्रोटोकॉल स्टेटस फ्रेम भेजता है और स्वचालित रूप से राइट बैरियर रिलीज़ करता है
- `FrameTx::release_head()` / `FrameTx::is_closed()`: मैन्युअल रूप से राइट बैरियर रिलीज़ करता है या जाँचता है कि क्लाइंट डिस्कनेक्ट हो गया है या नहीं
- `StreamTx(tx)`: `FrameTx` को लपेटने वाला सर्वर-साइड स्ट्रीमिंग सेंडर, जो `send(item)`, `send_raw(payload)` और `is_closed()` प्रदान करता है
- `StatusError`: एक्सट्रैक्टर या सहायक लॉजिक द्वारा फेंका गया स्टेटस एक्सिप्शन, जिसमें `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` और `message()` शामिल हैं
