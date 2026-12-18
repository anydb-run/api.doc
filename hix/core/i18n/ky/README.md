# hix/core

`hix` серверинин RPC негизги иштөө убактысы топтомдук сурамдарды чечмелөөгө, астындагы чакырууларды параллелдүү жана кезекте иштетүүгө, ошондой эле жоопторду бүткөрүлгөн тартипте агымдуу түрдө кайра жазууга жооптуу.

Жооп башкаруучусунун жазуу тосмосу аркылуу `Set-Cookie` менен жооп башкаруучуларын жазууну координациялайт; топтомдогу контексттик кэш аркылуу бир топтомдун ичиндеги идентификация, текшерүү коддору сыяктуу асинхрондуу алынган натыйжаларды кайра пайдаланат жана кардар байланышын үздүргөндө же убактысы өткөндө бүтө элек тапшырмаларды автоматтык түрдө токтотот.

Онлайн байланыш протоколу [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) бөлүмүндө, ал эми HTTP кызматынын негизи [http/srv](https://github.com/anydb-run/api/tree/main/http/srv) бөлүмүндө аныкталган.

## Колдонуу мисалы

`moon.pkg` файлына киргизиңиз:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

`RpcHandler` ишке ашырып, аны HTTP кызматы катары байланыштырыңыз:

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
      // Бир топтомдун ичинде бир нече жолу чакыруулар бир эле алып чыгуучунун натыйжасын бөлүшөт
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // `writes_head` жарыялангандан кийин жооп башкаруучулары менен Cookie'лерди коопсуз жазууга болот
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

// Маршрутизаторго байланыштырып, топтомдук иштетүү параметрлерин жөндөңүз
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Интерфейс түшүндүрмөсү

### Кызматты жөндөө жана конфигурациялоо

- `RpcHandler`: сервердик чекиттерди бөлүштүрүүнүн мүнөздөмөсү; `func_meta(func_id)` жана асинхрондуу `call(ctx, func_id, call_id, arg, tx)` ыкмаларын камтыйт.
- `FuncMeta`: функциянын статикалык жөндөө метадатысы; `is_stream`, `writes_head` жана `name` талааларын камтыйт, ал эми `FuncMeta::default()` аркылуу макулдашылган маанини түзүүгө болот.
- `RpcConfig`: топтомдук чектөөлөр жана убакыт чеги боюнча конфигурация; `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` жана `head_barrier_timeout_ms` параметрлерин камтыйт.
- `RpcConfig::max_raw_len()`: метадата чыгымдарын кошкондогу сурам денесинин байттык жогорку чегин эсептейт.
- `RpcService(handler, cfg?)`: `RpcHandler` объектисин `@srv.Service` катары ороп, `PUT` топтомдук сурамдарын кабыл алып, жооп кадрларын агымдуу түрдө кайтарат.
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: жооп башкаруучуларын жазуу тосмосуна күтүүнүн макулдашылган убакыт чеги (миллисекунд).

### Топтомдук контекст жана алып чыгуучулар

- `Ctx(req, extra_li?, resp_headers?)`: бир HTTP топтомдук сурамы үчүн бөлүшүлгөн аткаруу контексти.
- `Ctx::extract(key, loader)`: типтелген `ExtKey[T]` ачкычы боюнча бир топтомдун ичинде `loader` функциясын бир гана жолу аткарып, натыйжасын же катасын кэштейт.
- `ExtKey()`: глобалдык деңгээлде уникалдуу топтомдук алып чыгуучунун тип ачкычын бөлөт.
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: негизги сурамдын башкаруучуларын, домейн атын, талданган кардардын IP дарегин, сурам атрибуттарын жана чөйрө өзгөрмөлөрүн окуп берет.
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: тип байттары боюнча топтомдук кеңейтилген жүктү же текшерүү кодунун жообун окуп берет.
- `Ctx::resp_headers()`: жазуу тосмосу бошотулгандан кийин жиберилчү жооп башкаруучуларынын жыйындысын алат.
- `ClientIp` / `extract_client_ip(ctx)`: `@mw.RealIp` аркылуу же каршы тараптын дареги боюнча талданган кардардын IP дарегин алып чыгат; `to_string()` аркылуу сапка айландырат.
- `SetHeader(ctx)`: жооп башкаруучуларын жазуу үчүн `set(name, value)` жана `append(name, value)` ыкмаларын камсыздайт.
- `SetCookie(ctx)`: `Set-Cookie` башкаруучусун жазуу үчүн `set(attr)`, `set_max(name, value, domain?)` жана `del(name, domain?)` ыкмаларын камсыздайт.

### Жооп кадрлары жана агымдуу жөнөтүү

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: ийгиликтүү абал кадарын жана `icode` аркылуу коддолгон кайтаруу маанисин жөнөтөт.
- `FrameTx::send_err(err)`: иш жүзүндөгү катаны камтыган абал кадарын жана `icode` аркылуу коддолгон ката маанисин жөнөтөт.
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: белгиленген протокол абал кадарын жөнөтүп, жазуу тосмосун автоматтык түрдө бошотот.
- `FrameTx::release_head()` / `FrameTx::is_closed()`: жазуу тосмосун кол менен бошотот же кардардын байланышы үзүлгөнүн аныктайт.
- `StreamTx(tx)`: `FrameTx` объектисин ороп, сервер тараптагы агымдуу жөнөткүчтү камсыздайт; `send(item)`, `send_raw(payload)` жана `is_closed()` ыкмаларын сунуштайт.
- `StatusError`: алып чыгуучу же жардамчы логика тарабынан ташталган абалдык өзгөчө кырдаал; `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` жана `message()` ыкмаларын камтыйт.
