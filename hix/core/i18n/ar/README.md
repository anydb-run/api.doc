# hix/core

`hix` هو وقت التشغيل الأساسي لـ RPC في جانب الخادم، وهو مسؤول عن فك ترميز الطلبات المجمّعة، وجدولة الاستدعاءات الفرعية بالتوازي، وإعادة كتابة إطارات الاستجابة بالتدفق وفقًا لترتيب اكتمالها.

ينسّق كتابة `Set-Cookie` ورأس الاستجابة عبر حاجز كتابة لرأس الاستجابة، ويعيد استخدام نتائج الاستخلاص غير المتزامن مثل الهوية ورمز التحقق ضمن الدفعة نفسها من خلال ذاكرة تخزين مؤقتة لسياق الدفعة، ويلغي تلقائيًا المهام غير المكتملة عند انقطاع العميل أو انتهاء المهلة.

يُرجع تعريف بروتوكول الاتصال في البيئة التشغيلية إلى [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire)، بينما يُرجع أساس خدمة HTTP إلى [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## أمثلة على الاستخدام

استورد في `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

نفّذ `RpcHandler` وثبّته كخدمة HTTP:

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
      // تستفيد الاستدعاءات المتعددة ضمن الدفعة نفسها من نتيجة المستخلص نفسه
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // بعد التصريح عن writes_head يمكن كتابة رأس الاستجابة وCookie بأمان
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

// ثبّته على المُوجّه واضبط معلمات المعالجة المجمّعة
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## وصف الواجهات

### جدولة الخدمة وإعداداتها

- `RpcHandler`: يحدّد سمات توزيع نقاط النهاية في جانب الخادم، ويتضمن `func_meta(func_id)` والاستدعاء غير المتزامن `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: بيانات وصفية ثابتة لجدولة الدوال، وتتضمن الحقول `is_stream` و`writes_head` و`name`، ويمكن إنشاء قيمها الافتراضية باستخدام `FuncMeta::default()`
- `RpcConfig`: يحدّد قيود المعالجة المجمّعة وأوقات انتهاء المهلة، ويتضمن `batch_limit` و`max_arg_len` و`max_body_len` و`call_timeout_ms` و`stream_timeout_ms` و`head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: يحسب الحد الأقصى لبايتات جسم الطلب، بما في ذلك العبء الإضافي للبيانات الوصفية
- `RpcService(handler, cfg?)`: يغلف `RpcHandler` كـ `@srv.Service`، ويستقبل طلبات الدفعات عبر `PUT` ويعيد الإطارات بالتدفق
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: وقت انتهاء المهلة الافتراضي بالمللي ثانية للانتظار عند حاجز كتابة رأس الاستجابة

### سياق الدفعة والمستخلصات

- `Ctx(req, extra_li?, resp_headers?)`: سياق تنفيذ مشترك لطلب دفعات HTTP واحد
- `Ctx::extract(key, loader)`: يُنَفِّذ `loader` مرة واحدة فقط ضمن الدفعة نفسها وفقًا للمفتاح المُنمذج `ExtKey[T]`، مع تخزين النتيجة أو الخطأ مؤقتًا
- `ExtKey()`: يخصص مفتاحًا فريدًا عالميًا لنوع مستخلص الدفعة
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: تقرأ رأس الطلب الأساسي، واسم النطاق، وعنوان IP للعميل بعد تحليله، وسمات الطلب، ومتغيرات البيئة
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: تقرأ حمولة توسعة الدفعة أو إجابة رمز التحقق وفقًا للبايت النوعي
- `Ctx::resp_headers()`: تحصل على مجموعة رؤوس الاستجابة التي ستُرسَل بعد تحرير حاجز الكتابة
- `ClientIp` / `extract_client_ip(ctx)`: تستخرج عنوان IP للعميل بعد معالجته بواسطة `@mw.RealIp` أو تحليل عنوان الطرف الآخر، وتحوّله إلى سلسلة نصية باستخدام `to_string()`
- `SetHeader(ctx)`: توفر `set(name, value)` و`append(name, value)` لكتابة رؤوس الاستجابة
- `SetCookie(ctx)`: توفر `set(attr)` و`set_max(name, value, domain?)` و`del(name, domain?)` لكتابة `Set-Cookie`

### إطارات الاستجابة والإرسال بالتدفق

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: تُرسل إطار حالة النجاح والقيمة المُرجَعة المُشفّرة بـ `icode`
- `FrameTx::send_err(err)`: تُرسل إطار الخطأ المتعلق بالعملية والقيمة الخطأ المُشفّرة بـ `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: تُرسل إطار حالة بالبروتوكول المحدد وتحرر حاجز الكتابة تلقائيًا
- `FrameTx::release_head()` / `FrameTx::is_closed()`: تحرر حاجز الكتابة يدويًا أو تتحقق مما إذا كان العميل قد انقطع بالفعل
- `StreamTx(tx)`: يغلف `FrameTx` كمُرسل تدفقي في جانب الخادم، ويوفر `send(item)` و`send_raw(payload)` و`is_closed()`
- `StatusError`: استثناء حالة تُرمى من المستخلص أو من المنطق المساعد، ويتضمن `Status(@wire.State, Bytes)` و`from_state(state)` و`with_payload(state, val)` و`message()`
