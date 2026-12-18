# hix/core

`hix` — основно време на извршување на RPC-серверот, задолжено за декодирање на групните барања, паралелно распоредување на потповиките и стримско враќање на рамките со одговори во редоследот на завршувањето.

Преку бариерата за пишување на заглавјата на одговорот се координираат `Set-Cookie` и пишувањето на заглавјата; преку кешот на контекстот за групни операции се реупотребуваат асинхроните резултати за идентификација, кодови за потврда и слично од истата група, а недовршените задачи автоматски се откажуваат кога клиентот ќе ја прекине врската или ќе истече времето.

Дефиницијата на протоколот за комуникација во продукција е достапна во [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), а основата на HTTP-сервисот во [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Пример за употреба

Внесете го во `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Реализирајте `RpcHandler` и приклучете го како HTTP-сервис:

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
      // повеќекратните повици во истата група го споделуваат истиот резултат од екстракторот
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // по прогласувањето на writes_head може безбедно да се пишуваат заглавјата и Cookie-ата на одговорот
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

// приклучете го на рутирачот и конфигурирајте ги параметрите за групна обработка
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Опис на интерфејсот

### Распоредување и конфигурација на сервисот

- `RpcHandler`: карактеристики за дистрибуција на серверските крајни точки, вклучувајќи `func_meta(func_id)` и асинхроното `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: статички метадата за распоредување на функцијата, со полиња `is_stream`, `writes_head` и `name`; стандардната вредност може да се создаде со `FuncMeta::default()`
- `RpcConfig`: конфигурација за ограничувањата на групните операции и истекот на времето, вклучувајќи `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` и `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: ја пресметува горната граница во бајти за телото на барањето, вклучувајќи ги и трошоците за метадатата
- `RpcService(handler, cfg?)`: го обвиткува `RpcHandler` како `@srv.Service`, прима групни `PUT`-барања и стримски враќа рамки
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: стандардниот истек во милисекунди за чекање на бариерата за пишување на заглавјата на одговорот

### Контекст за групни операции и екстрактори

- `Ctx(req, extra_li?, resp_headers?)`: извршен контекст споделен за едно HTTP-барање со групни операции
- `Ctx::extract(key, loader)`: според типизираното клуче `ExtKey[T]`, го извршува `loader` само еднаш во рамките на истата група и го кешира резултатот или грешката
- `ExtKey()`: доделува глобално единствен клуч за типот на екстракторот за групни операции
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: ги читаат основните заглавја на барањето, доменот, разбраната IP-адреса на клиентот, атрибутите на барањето и променливите на средината
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: според типот во бајти го читаат дополнителниот товар за групните операции или одговорот на каптчата
- `Ctx::resp_headers()`: го враќа збирот од заглавјата на одговорот што ќе бидат испратени откако ќе се ослободи бариерата за пишување
- `ClientIp` / `extract_client_ip(ctx)`: ја извлекува IP-адресата на клиентот преку `@mw.RealIp` или преку разрешување на адресата на спротивниот крај; `to_string()` ја претвора во низа
- `SetHeader(ctx)`: обезбедува `set(name, value)` и `append(name, value)` за пишување во заглавјата на одговорот
- `SetCookie(ctx)`: обезбедува `set(attr)`, `set_max(name, value, domain?)` и `del(name, domain?)` за пишување на `Set-Cookie`

### Рамки со одговори и стримско испраќање

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: испраќа рамка со успешен статус и вредност на враќање кодирана со `icode`
- `FrameTx::send_err(err)`: испраќа рамка со деловна грешка и вредност на грешката кодирана со `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: испраќа рамка со зададен протоколен статус и автоматски ја ослободува бариерата за пишување
- `FrameTx::release_head()` / `FrameTx::is_closed()`: рачно ја ослободува бариерата за пишување или проверува дали клиентот веќе ја прекинал врската
- `StreamTx(tx)`: обвиткувач за стримско испраќање на серверската страна што го обвиткува `FrameTx`, со `send(item)`, `send_raw(payload)` и `is_closed()`
- `StatusError`: статусна исклучителна состојба што ја фрлаат екстракторите или помошната логика, со `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` и `message()`
