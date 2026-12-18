# hix/core

Ядро часу выканання RPC-сервера `hix`, якое адказвае за дэкадаванне пакетных запытаў, паралельнае планаванне падзапрашэнняў і паэтапнае запісванне кадры адказу ў парадку іх завяршэння.

Каардынуе запіс `Set-Cookie` і загалоўкаў адказу праз бар'ер запісу загалоўкаў; паўторна выкарыстоўвае кэш кантэксту пакета для вынікаў асінхроннага атрымання аўтэнтыфікацыі, кодаў праверкі і іншых даных; аўтаматычна адмяняе незавершаныя задачы пры раз'яднанні кліента або часе чакання.

Апісанне пратакола сеткавай камунікацыі гл. у [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), а аснову HTTP-сервісу — у [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Прыклад выкарыстання

Падключыце ў `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Рэалізуйце `RpcHandler` і зарэгіструйце яго як HTTP-сервіс:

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
      // Некалькі выклікаў у межах аднаго пакета дзеляцца адным вынікам экстрактара
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Пасля дэкларацыі writes_head можна бяспечна запісваць загалоўкі адказу і Cookie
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

// Зарэгіструйце ў маршрутызатары і задайце параметры пакетнай апрацоўкі
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Апісанне інтэрфейсаў

### Планаванне і канфігурацыя сервісу

- `RpcHandler`: характарыстыкі размеркавання серверных канцавых пунктаў, уключаючы `func_meta(func_id)` і асінхронны `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: статычныя метаданыя для планавання функцый, якія ўтрымліваюць палі `is_stream`, `writes_head` і `name`; стандартныя значэнні можна стварыць з дапамогай `FuncMeta::default()`
- `RpcConfig`: канфігурацыя абмежаванняў пакетаў і часу чакання, якая ўключае `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` і `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: вылічвае верхнюю мяжу памеру цела запыту ў байтах уключна з накладнымі выдаткамі на метаданыя
- `RpcService(handler, cfg?)`: абагортвае `RpcHandler` у `@srv.Service`, прымае пакетныя запыты `PUT` і паэтапна вяртае кадры
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: стандартны час чакання ў мілісекундах для бар'ера запісу загалоўкаў адказу

### Кантэкст пакета і экстрактары

- `Ctx(req, extra_li?, resp_headers?)`: выканаўчы кантэкст, агульны для аднаго пакетнага HTTP-запыту
- `Ctx::extract(key, loader)`: для тыпаванага ключа `ExtKey[T]` выконвае `loader` толькі адзін раз у межах аднаго пакета і кэшуе вынік або памылку
- `ExtKey()`: выдзяляе глабальна ўнікальны ключ тыпу экстрактара для пакета
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: чытаюць ніжэйшыя загалоўкі запыту, дамен, разабраны IP-адрас кліента, уласцівасці запыту і зменныя асяроддзя
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: чытаюць пашыраную нагрузку пакета або адказ на капчу паводле тыпу ў байтах
- `Ctx::resp_headers()`: атрымлівае набор загалоўкаў адказу, якія будуць адпраўлены пасля вызвалення бар'ера запісу
- `ClientIp` / `extract_client_ip(ctx)`: атрымлівае IP-адрас кліента праз `@mw.RealIp` або шляхам разбору адраса аддаленага боку; `to_string()` ператварае яго ў радок
- `SetHeader(ctx)`: прапануе `set(name, value)` і `append(name, value)` для запісу загалоўкаў адказу
- `SetCookie(ctx)`: прапануе `set(attr)`, `set_max(name, value, domain?)` і `del(name, domain?)` для запісу `Set-Cookie`

### Кадры адказу і паэтапная адпраўка

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: адпраўляе кадр поспеху і вяртальнае значэнне з кодам `icode`
- `FrameTx::send_err(err)`: адпраўляе кадр службовай памылкі і значэнне памылкі з кодам `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: адпраўляе кадр пратакольнага стану і аўтаматычна вызваляе бар'ер запісу
- `FrameTx::release_head()` / `FrameTx::is_closed()`: ручна вызваляе бар'ер запісу або працуе, ці не раз'яднаўся кліент
- `StreamTx(tx)`: абагортвае `FrameTx` у серверны паэтапны адпраўнік, прапануючы `send(item)`, `send_raw(payload)` і `is_closed()`
- `StatusError`: выключэнне стану, якое кідаецца экстрактарам або дапаможнай логікай; уключае `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` і `message()`
