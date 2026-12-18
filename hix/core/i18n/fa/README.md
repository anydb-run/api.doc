# hix/core

`hix` ران‌تایم اصلی RPC سمت سرور است؛ مسئول رمزگشایی درخواست‌های دسته‌ای، زمان‌بندی هم‌زمان فراخوانی‌های فرعی و بازنویسی جریان‌وار فریم‌های پاسخ به ترتیب تکمیل.

از طریق مانع بازنویسی سرپایهٔ پاسخ، نوشتن `Set-Cookie` و سرپایه‌های پاسخ را هماهنگ می‌کند؛ با کش زمینهٔ دسته‌ای، نتایج استخراج غیرهمگام نظیر هویت و کد تأیید را درون یک دسته بازنشانی می‌کند و در صورت قطع ارتباط یا انقضای مهلت مشتری، وظایف ناتمام را به‌طور خودکار لغو می‌کند.

تعریف پروتکل ارتباطی عملیاتی در [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) و زیرساخت سرویس HTTP در [http/srv](https://github.com/anydb-run/api/tree/main/http/srv) آمده است.

## نمونهٔ استفاده

وارد کردن در `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

پیاده‌سازی `RpcHandler` و ثبت آن به‌عنوان سرویس HTTP:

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
      // فراخوانی‌های متعدد درون یک دسته، نتایج یک استخراج‌کننده را به‌اشتراک می‌گذارند
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // پس از اعلام writes_head، نوشتن سرپایه‌های پاسخ و کوکی به‌طور ایمن امکان‌پذیر است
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

// اتصال به مسیریاب و پیکربندی پارامترهای پردازش دسته‌ای
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## توضیح رابط

### زمان‌بندی و پیکربندی سرویس

- `RpcHandler`: ویژگی توزیع نقاط پایانی سمت سرور، شامل `func_meta(func_id)` و فراخوانی غیرهمگام `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: متادادهٔ ثابت زمان‌بندی تابع، شامل فیلدهای `is_stream`، `writes_head` و `name`؛ مقدار پیش‌فرض با `FuncMeta::default()` قابل ساخت است
- `RpcConfig`: پیکربندی محدودیت‌های دسته‌ای و مهلت‌ها، شامل `batch_limit`، `max_arg_len`، `max_body_len`، `call_timeout_ms`، `stream_timeout_ms` و `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: محاسبهٔ سقف بایتی بدنهٔ درخواست با احتساب سربار متاداده
- `RpcService(handler, cfg?)`: پیچیدن `RpcHandler` در قالب `@srv.Service`؛ دریافت درخواست‌های دسته‌ای `PUT` و بازنویسی جریان‌وار فریم‌ها
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: مهلت پیش‌فرض انتظار مانع بازنویسی سرپایهٔ پاسخ بر حسب میلی‌ثانیه

### زمینهٔ دسته‌ای و استخراج‌کننده

- `Ctx(req, extra_li?, resp_headers?)`: زمینهٔ اجرایی مشترک برای یک درخواست دسته‌ای HTTP
- `Ctx::extract(key, loader)`: با کلید نوع‌دار `ExtKey[T]`، `loader` را درون یک دسته تنها یک‌بار اجرا و نتیجه یا خطا را در کش ذخیره می‌کند
- `ExtKey()`: تخصیص کلید نوعی منحصربه‌فرد در سطح کل سیستم برای استخراج‌کنندهٔ دسته‌ای
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: خواندن سرپایه‌های درخواست زیرین، نام دامنه، IP مشتری پس از تحلیل، ویژگی‌های درخواست و متغیرهای محیطی
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: خواندن بار افزونهٔ دسته‌ای یا پاسخ کد تأیید بر اساس نوع بایتی
- `Ctx::resp_headers()`: دریافت مجموعهٔ سرپایه‌های پاسخی که پس از آزاد شدن مانع بازنویسی ارسال می‌شوند
- `ClientIp` / `extract_client_ip(ctx)`: استخراج IP مشتری که توسط `@mw.RealIp` یا تحلیل آدرس طرف مقابل به‌دست آمده؛ `to_string()` آن را به رشته تبدیل می‌کند
- `SetHeader(ctx)`: فراهم کردن `set(name, value)` و `append(name, value)` برای نوشتن سرپایه‌های پاسخ
- `SetCookie(ctx)`: فراهم کردن `set(attr)`، `set_max(name, value, domain?)` و `del(name, domain?)` برای نوشتن `Set-Cookie`

### فریم‌های پاسخ و ارسال جریان‌وار

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: ارسال فریم وضعیت موفق و مقدار برگشتی با کدگذاری `icode`
- `FrameTx::send_err(err)`: ارسال فریم خطای کسب‌وکار و مقدار خطا با کدگذاری `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: ارسال فریم وضعیت پروتکل مشخص‌شده و آزادسازی خودکار مانع بازنویسی
- `FrameTx::release_head()` / `FrameTx::is_closed()`: آزادسازی دستی مانع بازنویسی یا بررسی قطع ارتباط مشتری
- `StreamTx(tx)`: فرستندهٔ جریان‌وار سمت سرور برای `FrameTx`؛ با ارائهٔ `send(item)`، `send_raw(payload)` و `is_closed()`
- `StatusError`: استثنا وضعیت‌ای که استخراج‌کننده یا منطق کمکی پرتاب می‌کند؛ شامل `Status(@wire.State, Bytes)`، `from_state(state)`، `with_payload(state, val)` و `message()`
