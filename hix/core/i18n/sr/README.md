# hix/core

`hix` серверски RPC основни ранијер, задужен за декодирање пакетних захтева, конкурентно распоређивање подпозивања и враћање оквира одговора у редоследу завршетка.

Координира уписивање заглавља одговора и `Set-Cookie` помоћу баријере за уписивање заглавља; поново користи резултате асинхроних извлачења попут идентификационих података и кодова за потврду из исте пакетне групе преко кеша контекста пакетне групе, а аутоматски отказује незаверене задатке када се клијент искључи или истекне време чекања.

Дефиниција протокола за комуникацију у производњи налази се у [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), а основа HTTP сервиса у [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Пример употребе

Увести у `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Реализовати `RpcHandler` и прикључити га као HTTP сервис:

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
      // Више позива у истој пакетној групи деле исти резултат извлачења
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Након декларисања writes_head може се безбедно уписивати у заглавље одговора и Cookie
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

// Прикључити на рутер и конфигурисати параметре пакетне обраде
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Опис интерфејса

### Распоред и конфигурација сервиса

- `RpcHandler`: обележје дистрибуције серверских тачака, које садржи `func_meta(func_id)` и асинхрони `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: статички метадата за распоређивање функција, са пољима `is_stream`, `writes_head` и `name`; подразумевану вредност могуће је изградити помоћу `FuncMeta::default()`
- `RpcConfig`: конфигурација ограничења пакетне групе и времена чекања, која садржи `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` и `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: израчунава горњу границу броја бајтова тела захтева, укључујући и трошкове метадата
- `RpcService(handler, cfg?)`: обавија `RpcHandler` у `@srv.Service`, прима пакетне `PUT` захтеве и враћа оквире у токовном режиму
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: подразумевано време чекања у милисекундама за баријеру при уписивању заглавља одговора

### Контекст пакетне групе и извлачење

- `Ctx(req, extra_li?, resp_headers?)`: извршни контекст који деле сви захтеви у једном HTTP пакету
- `Ctx::extract(key, loader)`: за типизовани кључ `ExtKey[T]` извршава `loader` само једном у оквиру исте пакетне групе и кешира резултат или грешку
- `ExtKey()`: додељује глобално јединствен кључ типа за извлачење пакетне групе
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: читају основна заглавља захтева, домен, анализирану IP адресу клијента, атрибуте захтева и променљиве окружења
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: читају пакетни екстензиони оптерећај или одговор на капчу према типу бајта
- `Ctx::resp_headers()`: враћа скуп заглавља одговора која ће бити послата након ослобађања баријере за уписивање заглавља
- `ClientIp` / `extract_client_ip(ctx)`: извлачи IP адресу клијента након примене `@mw.RealIp` или анализе адресе супротног краја; `to_string()` је претвара у низ
- `SetHeader(ctx)`: пружа `set(name, value)` и `append(name, value)` за уписивање у заглавље одговора
- `SetCookie(ctx)`: пружа `set(attr)`, `set_max(name, value, domain?)` и `del(name, domain?)` за уписивање `Set-Cookie`

### Оквири одговора и слање у токовном режиму

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: шаљу оквир успешног статуса и враћену вредност кодирану помоћу `icode`
- `FrameTx::send_err(err)`: шаље оквир пословне грешке и вредност грешке кодирану помоћу `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: шаљу оквир са задатим протоколним статусом и аутоматски ослобађају баријеру за уписивање заглавља
- `FrameTx::release_head()` / `FrameTx::is_closed()`: ручно ослобађају баријеру за уписивање заглавља или проверавају да ли се клијент већ искључио
- `StreamTx(tx)`: обавијава `FrameTx` у серверски слањач у токовном режиму и пружа `send(item)`, `send_raw(payload)` и `is_closed()`
- `StatusError`: изузетак статуса који бацају извлачење или помоћна логика; садржи `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` и `message()`
