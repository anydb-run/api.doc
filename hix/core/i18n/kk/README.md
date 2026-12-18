# hix/core

`hix` серверлік RPC негізгі орындалу ортасы, топтамалық сұрауларды декодтауға, қосымша шақыруларды параллель кестелеуге және орындалу реті бойынша жауап кадрларын ағындық түрде қайтаруға жауапты.

Жауап басының жазу тосқауылы арқылы `Set-Cookie` пен жауап басқаларын жазуды үйлестіреді, топтамалық контекст кэші арқылы бір топтама ішіндегі асинхронды алынған нәтижелерді (тұлғапарыз, тексеру коды т.б.) қайта пайдаланады, сондай-ақ клиент байланысын үзгенде немесе уақыт шегі аяқталғанда аяқталмаған тапсырмаларды автоматты түрде тоқтатады.

Онлайн байланыс хаттамасының анықтамасы [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) бөлімінде, ал HTTP қызмет негізі [http/srv](https://github.com/anydb-run/api/tree/main/http/srv) бөлімінде берілген.

## Қолдану мысалы

`moon.pkg` ішінде импорттаңыз:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

`RpcHandler` іске асырымын жасап, оны HTTP қызметі ретінде тіркеңіз:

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
      // Бір топтама ішіндегі бірнеше шақыру бір алушының нәтижесін ортақ пайдаланады
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // writes_head жарияланғаннан кейін жауап басқалары мен Cookie деректерін қауіпсіз жазуға болады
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

// Маршрутизаторға тіркеп, топтамалау параметрлерін баптаңыз
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Интерфейстер сипаттамасы

### Қызметті кестелеу және баптау

- `RpcHandler`: серверлік нүктені тарату сипаттамасы, `func_meta(func_id)` және асинхронды `call(ctx, func_id, call_id, arg, tx)` әдістерін қамтиды
- `FuncMeta`: функцияның статикалық кестелеу метадеректері, `is_stream`, `writes_head` және `name` өрістерін қамтиды; стандартты мәнді `FuncMeta::default()` арқылы құруға болады
- `RpcConfig`: топтамалау шектеулері мен уақыт шегтерінің баптаулары, `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` және `head_barrier_timeout_ms` өрістерін қамтиды
- `RpcConfig::max_raw_len()`: метадеректер шығындарын ескергендегі сұрау денесінің байтпен есептелген жоғарғы шегін есептейді
- `RpcService(handler, cfg?)`: `RpcHandler` нысанын `@srv.Service` ретінде орап, `PUT` топтамалық сұрауларын қабылдап, кадрларды ағындық түрде қайтарады
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: жауап басын жазу тосқауылын күтудің стандартты миллисекундпен уақыт шегі

### Топтамалық контекст және алушылар

- `Ctx(req, extra_li?, resp_headers?)`: бір HTTP топтамалық сұрауына ортақ орындалу контексті
- `Ctx::extract(key, loader)`: типтелген `ExtKey[T]` кілтін бойынша бір топтама ішінде `loader` функциясын тек бір рет орындап, нәтижені немесе қатені кэштейді
- `ExtKey()`: топтамалық алушының типі үшін бүкіл жүйе бойынша бірегей кілт бөледі
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: негізгі сұраудың басқаларын, домен атауын, анықталған клиент IP-сін, сұрау атрибуттарын және орта айнымалыларын оқиды
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: тип байты бойынша топтамалық кеңейтілген жүкті немесе тексеру кодының жауабын оқиды
- `Ctx::resp_headers()`: жазу тосқауылы босатылғаннан кейін жіберілетін жауап басқалары жиынын алады
- `ClientIp` / `extract_client_ip(ctx)`: `@mw.RealIp` арқылы немесе қарсы жақтың мекенжайын талдау арқылы анықталған клиент IP-сін алады; `to_string()` арқылы жолға айналдырады
- `SetHeader(ctx)`: жауап басқаларын жазу үшін `set(name, value)` және `append(name, value)` әдістерін ұсынады
- `SetCookie(ctx)`: `Set-Cookie` басқаларын жазу үшін `set(attr)`, `set_max(name, value, domain?)` және `del(name, domain?)` әдістерін ұсынады

### Жауап кадрлары және ағындық жіберу

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: сәтті орындалу күйінің кадрын және `icode` арқылы кодталған қайтару мәнін жібереді
- `FrameTx::send_err(err)`: қолданба қатесінің кадрын және `icode` арқылы кодталған қате мәнін жібереді
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: белгіленген хаттама күйінің кадрын жіберіп, жазу тосқауылын автоматты түрде босатады
- `FrameTx::release_head()` / `FrameTx::is_closed()`: жазу тосқауылын қолмен босатады немесе клиенттің байланысын үзген-үзбегенін анықтайды
- `StreamTx(tx)`: `FrameTx` нысанын орап, серверлік ағындық жіберу құралын ұсынады; `send(item)`, `send_raw(payload)` және `is_closed()` әдістерін қамтиды
- `StatusError`: алушы немесе көмекші логика тастайтын күй ақауы; `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` және `message()` мүшелерін қамтиды
