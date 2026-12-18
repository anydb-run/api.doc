# hix/core

`hix` سروس سائیڈ RPC کا مرکزی رن ٹائم، جس کی ذمہ داری بچہ وار درخواستوں کو ڈیکوڈ کرنا، ذیلی کالز کو متوازی طور پر شیڈول کرنا اور مکمل ہونے کی ترتیب کے مطابق ری اسپانس فریمز کو اسٹریم کرتے ہوئے واپس لکھنا ہے۔

ری اسپانس ہیڈر رائٹ باریر کے ذریعے `Set-Cookie` اور ری اسپانس ہیڈرز کی رایتنگ کو مربوط کرتا ہے، اسی بچے کے اندر آئیڈینٹیٹی، تصدیقی کوڈ وغیرہ کے ایسنگنوس ایکسٹریکٹڈ ریزلٹس کو دوبارہ استعمال کرنے کے لیے بچہ وار کنٹیکسٹ کیش استعمال کرتا ہے، اور کلائنٹ کے ڈسکنیکٹ یا ٹائم آؤٹ پر ناقملہ ٹاسکس کو خودکار طور پر منسوخ کر دیتا ہے۔

آن لائن کمیونیکیشن پروٹوکول کی تعریف [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) میں دیکھیں، HTTP سروس بیس [http/srv](https://github.com/anydb-run/api/tree/main/http/srv) میں موجود ہے۔

## استعمال کا نمونہ

`moon.pkg` میں درآمد کریں:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

`RpcHandler` کو نافذ کریں اور اسے HTTP سروس کے طور پر منسلک کریں:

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
      // اسی بچے کے اندر متعدد کالز ایک ہی ایکسٹریکٹر ریزلٹ شیئر کرتی ہیں
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // writes_head اعلام کرنے کے بعد ری اسپانس ہیڈرز اور Cookie کو محفوظ طریقے سے لکھا جا سکتا ہے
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

// روٹر سے منسلک کریں اور بچہ وار پروسیسنگ پیرامیٹرز ترتیب دیں
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## انٹرفیس کی وضاحت

### سروس شیڈولنگ اور کنفیگریشن

- `RpcHandler`: سروس سائیڈ ایپوائنٹ ڈسپاچ ٹریٹ، جس میں `func_meta(func_id)` اور ایسنگنوس `call(ctx, func_id, call_id, arg, tx)` شامل ہیں
- `FuncMeta`: فنکشن کی اسٹیک شیڈولنگ میٹا ڈیٹا، جس میں `is_stream`، `writes_head` اور `name` فیلڈز ہیں؛ ڈیفالٹ قدر `FuncMeta::default()` سے بنائی جا سکتی ہے
- `RpcConfig`: بچہ وار حدوں اور ٹائم آؤٹ کنفیگریشن، جس میں `batch_limit`، `max_arg_len`، `max_body_len`، `call_timeout_ms`، `stream_timeout_ms` اور `head_barrier_timeout_ms` شامل ہیں
- `RpcConfig::max_raw_len()`: میٹا ڈیٹا اوور ہیڈ سمیت درخواست باڈی کی بائٹس کی زیادہ سے زیادہ حد کا حساب لگاتا ہے
- `RpcService(handler, cfg?)`: `RpcHandler` کو `@srv.Service` کے طور پر پیکیج کرتا ہے، `PUT` بچہ وار درخواستیں وصول کرتا ہے اور فریمز کو اسٹریم کرتے ہوئے واپس بھیجتا ہے
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: ری اسپانس ہیڈر رائٹ باریر کے لیے ڈیفالٹ انتظار ٹائم آؤٹ (ملی سیکنڈ)

### بچہ وار کنٹیکسٹ اور ایکسٹریکٹر

- `Ctx(req, extra_li?, resp_headers?)`: ایک HTTP بچہ وار درخواست کے لیے مشترکہ ایگزیکوشن کنٹیکسٹ
- `Ctx::extract(key, loader)`: ٹائپ شدہ کلید `ExtKey[T]` کے مطابق اسی بچے کے اندر `loader` کو صرف ایک بار چلاتا ہے اور ریزلٹ یا ایرر کو کیش کرتا ہے
- `ExtKey()`: عالمی طور پر منفرد بچہ وار ایکسٹریکٹر ٹائپ کلید مختص کرتا ہے
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: بنیادی درخواست ہیڈرز، ڈومین، تجزیہ شدہ کلائنٹ IP، درخواست کی خصوصیات اور ماحولیاتی متغیرات پڑھتے ہیں
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: ٹائپ بائٹس کے مطابق بچہ وار اضافی پیلوڈ یا تصدیقی کوڈ کا جواب پڑھتے ہیں
- `Ctx::resp_headers()`: وہ ری اسپانس ہیڈرز کا مجموعہ حاصل کرتا ہے جو رائٹ باریر ریلیز ہونے کے بعد بھیجے جائیں گے
- `ClientIp` / `extract_client_ip(ctx)`: `@mw.RealIp` یا اوپوزنگ ایڈریس تجزیے کے ذریعے کلائنٹ IP نکالتا ہے؛ `to_string()` اسے اسٹرنگ میں تبدیل کرتا ہے
- `SetHeader(ctx)`: ری اسپانس ہیڈرز لکھنے کے لیے `set(name, value)` اور `append(name, value)` فراہم کرتا ہے
- `SetCookie(ctx)`: `Set-Cookie` لکھنے کے لیے `set(attr)`، `set_max(name, value, domain?)` اور `del(name, domain?)` فراہم کرتا ہے

### ری اسپانس فریمز اور اسٹریم کرتے ہوئے ارسال

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: کامیابی اسٹیٹس فریم اور `icode` کوڈ شدہ واپسی قدر بھیجتا ہے
- `FrameTx::send_err(err)`: کاروباری ایرر فریم اور `icode` کوڈ شدہ ایرر قدر بھیجتا ہے
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: مخصوص پروٹوکول اسٹیٹس فریم بھیجتا ہے اور رائٹ باریر کو خودکار طور پر ریلیز کرتا ہے
- `FrameTx::release_head()` / `FrameTx::is_closed()`: رائٹ باریر کو دستی طور پر ریلیز کرتا ہے یا یہ جانچتا ہے کہ کلائنٹ ڈسکنیکٹ ہو چکا ہے یا نہیں
- `StreamTx(tx)`: `FrameTx` کو پیکیج کرنے والا سروس سائیڈ اسٹریم سینڈر، جو `send(item)`، `send_raw(payload)` اور `is_closed()` فراہم کرتا ہے
- `StatusError`: ایکسٹریکٹر یا معاون لاجک کے پھینکے گئے اسٹیٹس ایکسسیپشنز، جن میں `Status(@wire.State, Bytes)`، `from_state(state)`، `with_payload(state, val)` اور `message()` شامل ہیں
