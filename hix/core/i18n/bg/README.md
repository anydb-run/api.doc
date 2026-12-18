# hix/core

`hix` сървърноядро RPC работен механизъм, отговорен за декодиране на пакетни заявки, паралелно планиране на подизвиквания и поточно записване на отговорните кадри в реда на тяхното завършване.

Чрез бариера за запис в заглавките на отговора координира записването на `Set-Cookie` и заглавките на отговора; чрез кеш на контекста за пакетите преизползва асинхронно извлечените резултати за идентификация, кодове за потвърждение и други в рамките на един пакет и автоматично отменя незавършените задачи при прекъсване или изтичане на времето от страна на клиента.

Определението на протокола за онлайн комуникация е в [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), а основата на HTTP услугата — в [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Пример за използване

Внесете в `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Реализирайте `RpcHandler` и го регистрирайте като HTTP услуга:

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
      // Многократните извиквания в рамките на един пакет споделят един и същ резултат от извличача
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // След декларирането на writes_head можете безопасно да записвате заглавки и бисквитки в отговора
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

// Регистрирайте го в маршрутизатора и конфигурирайте параметрите за пакетна обработка
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Описание на интерфейсите

### Планиране и конфигуриране на услугата

- `RpcHandler`: характеристика за разпределяне на крайните точки на сървъра, включваща `func_meta(func_id)` и асинхронното `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: статични метаданни за планирането на функцията, съдържащи полетата `is_stream`, `writes_head` и `name`; стандартните стойности могат да бъдат създадени чрез `FuncMeta::default()`
- `RpcConfig`: конфигурация за ограниченията на пакетите и изтичането на времето, включваща `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` и `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: изчислява максималния размер в октети на тялото на заявката, включително разходите за метаданни
- `RpcService(handler, cfg?)`: обвива `RpcHandler` като `@srv.Service`, приема пакетни заявки по `PUT` и връща кадрите поточно
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: стандартното време за изчакване в милисекунди при бариерата за запис на заглавките на отговора

### Контекст на пакета и извличачи

- `Ctx(req, extra_li?, resp_headers?)`: контекст за изпълнение, споделен от една пакетна HTTP заявка
- `Ctx::extract(key, loader)`: изпълнява `loader` само веднъж в рамките на един пакет според типизирания ключ `ExtKey[T]` и кеша резултата или грешката
- `ExtKey()`: присвоява глобално уникален тип ключ за извличача на пакета
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: четят съответно заглавките на базовата заявка, домейна, разпознатия IP адрес на клиента, атрибутите на заявката и променливите на средата
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: четат разширеното натоварване на пакета или отговора на каптча според типа в октети
- `Ctx::resp_headers()`: получава съвкупността от заглавки на отговора, които ще бъдат изпратени след освобождаването на бариерата за запис
- `ClientIp` / `extract_client_ip(ctx)`: извлича IP адреса на клиента чрез `@mw.RealIp` или чрез разрешаване на адреса на връзката; `to_string()` го преобразува в низ
- `SetHeader(ctx)`: предоставя `set(name, value)` и `append(name, value)` за записване на заглавки в отговора
- `SetCookie(ctx)`: предоставя `set(attr)`, `set_max(name, value, domain?)` и `del(name, domain?)` за записване на `Set-Cookie`

### Отговорни кадри и поточно изпращане

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: изпраща кадър с успешен статус и връща стойността, кодирана в `icode`
- `FrameTx::send_err(err)`: изпраща кадър с грешка от бизнес ниво и стойност на грешката, кодирана в `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: изпраща кадър с посочен протоколен статус и автоматично освобождава бариерата за запис
- `FrameTx::release_head()` / `FrameTx::is_closed()`: ръчно освобождава бариерата за запис или проверява дали клиентът вече е прекъснал връзката
- `StreamTx(tx)`: обвива `FrameTx` като поточен изпращач на сървъра и предоставя `send(item)`, `send_raw(payload)` и `is_closed()`
- `StatusError`: изключение за статус, хвърляно от извличача или спомагателната логика; съдържа `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` и `message()`
