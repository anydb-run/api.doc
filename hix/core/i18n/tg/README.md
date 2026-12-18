# hix/core

`hix` — моҳияти вақти иҷрои RPC-и серверӣ, ки барои декод кардани дархостҳои дастаҷамъона, ҷадвалбандии ҳамзамони бархӯрдҳои зерӣ ва бо тартиби анҷомёбӣ навиштани ҷараёнии чаҳорчӯбаҳои ҷавоб масъул аст.

Бо истифода аз монеаи навиштани сарлавҳаҳои ҷавоб, навиштани `Set-Cookie` ва сарлавҳаҳои ҷавобро мувофиқ месозад; натиҷаҳои гирифтани асинхронӣ, аз қабили маълумоти тасдиқи шахсият ва рамзҳои тасдиқро дар дохили як даста тавассути кэши контексти дастаҷамъона дубора истифода мебарад ва ҳангоми қатъ шудани пайвастагӣ ё гузаштани муҳлат аз ҷониби муштарӣ вазифаҳои иҷро нашударо худкор бекор мекунад.

Таърифи протоколи муоширати онлайнӣ дар [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) ва пояи хидмати HTTP дар [http/srv](https://github.com/anydb-run/api/tree/main/http/srv) оварда шудааст.

## Мисоли истифода

Дар `moon.pkg` ворид кунед:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

`RpcHandler`-ро амалӣ карда, онро ҳамчун хидмати HTTP пайваст кунед:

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
      // Бархӯрдҳои такрорӣ дар дохили як даста натиҷаи як экстракторро ба таври муштарак истифода мебаранд
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Пас аз эълони writes_head метавон сарлавҳаҳои ҷавоб ва Cookie-ро бо бехатарӣ нависед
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

// Ба роутер пайваст карда, параметрҳои коркарди дастаҷамъонаро танзим кунед
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Шарҳи интерфейсҳо

### Ҷадвалбандӣ ва танзими хидмат

- `RpcHandler`: хусусияти тақсимоти нуқтаҳои ниҳоии серверӣ, ки `func_meta(func_id)` ва `call(ctx, func_id, call_id, arg, tx)`-и асинхрониро дар бар мегирад
- `FuncMeta`: метадатаи статикӣ барои ҷадвалбандии функсия, ки майдонҳои `is_stream`, `writes_head` ва `name`-ро дар бар мегирад; барои сохтани қимати пешфарз метавон `FuncMeta::default()`-ро истифода бурд
- `RpcConfig`: танзимоти маҳдудияти дастаҷамъона ва муҳлат, ки `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` ва `head_barrier_timeout_ms`-ро дар бар мегирад
- `RpcConfig::max_raw_len()`: ҳадди болоии байтҳои баданаи дархостро бо ҳисоб кардани хароҷоти метадата ҳисоб мекунад
- `RpcService(handler, cfg?)`: `RpcHandler`-ро ба шакли `@srv.Service` мепечонад, дархостҳои дастаҷамъонаи `PUT`-ро қабул карда, чаҳорчӯбаҳоро ба таври ҷараёнӣ бармегардонад
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: муҳлати пешфарзи интизорӣ барои монеаи навиштани сарлавҳаҳои ҷавоб бо миллисония

### Контексти дастаҷамъона ва экстракторҳо

- `Ctx(req, extra_li?, resp_headers?)`: контексти иҷроӣ, ки барои як дархости дастаҷамъонаи HTTP ба таври муштарак истифода мешавад
- `Ctx::extract(key, loader)`: бо истифода аз калиди навъшудаи `ExtKey[T]`, дар дохили як даста `loader`-ро як бор иҷро карда, натиҷа ё хаторо кэш мекунад
- `ExtKey()`: калиди ягонаи глобалӣ барои навъи экстрактори дастаҷамъона ҷудо мекунад
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: сарлавҳаҳои дархости асосӣ, домейн, IP-и муштарии таҳлилшуда, хусусиятҳои дархост ва тағйирёбандаҳои муҳитро мехонанд
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: бо истифода аз байти навъ, бори иловагии дастаҷамъона ё ҷавоби рамзи тасдиқро мехонанд
- `Ctx::resp_headers()`: маҷмӯи сарлавҳаҳои ҷавобро, ки пас аз озод кардани монеаи навишт фарсоида мешаванд, мегирад
- `ClientIp` / `extract_client_ip(ctx)`: IP-и муштариро, ки тавассути `@mw.RealIp` ё таҳлили суроғаи тарафи муқобил гирифта шудааст, мекашанд; `to_string()` онро ба сатр табдил медиҳад
- `SetHeader(ctx)`: функсияҳои `set(name, value)` ва `append(name, value)`-ро барои навиштани сарлавҳаҳои ҷавоб пешниҳод мекунад
- `SetCookie(ctx)`: функсияҳои `set(attr)`, `set_max(name, value, domain?)` ва `del(name, domain?)`-ро барои навиштани `Set-Cookie` пешниҳод мекунад

### Чаҳорчӯбаҳои ҷавоб ва фиристодани ҷараёнӣ

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: чаҳорчӯбаи ҷавоби муваффақ ва қимати баргардондашудаи рамзгузоришудаи `icode`-ро мефиристад
- `FrameTx::send_err(err)`: чаҳорчӯбаи хатои хидматӣ ва қимати хатои рамзгузоришудаи `icode`-ро мефиристад
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: чаҳорчӯбаи ҷавобро бо ҳолати муайяни протокол мефиристад ва монеаи навиштро худкор озод мекунад
- `FrameTx::release_head()` / `FrameTx::is_closed()`: монеаи навиштро дастӣ озод мекунад ё муайян мекунад, ки пайвастагии муштарӣ қатъ шудааст ё не
- `StreamTx(tx)`: фиристандаи ҷараёнии сервериро барои `FrameTx` мепечонад ва функсияҳои `send(item)`, `send_raw(payload)` ва `is_closed()`-ро пешниҳод мекунад
- `StatusError`: истиснои ҳолатест, ки аз ҷониби экстрактор ё мантиқи ёрирасон партофта мешавад; он `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` ва `message()`-ро дар бар мегирад
