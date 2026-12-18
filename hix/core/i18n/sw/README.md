# hix/core

Msingi wa kimya wa RPC upandani wa seva wa `hix`, unaojibu kukuataa maombi ya kikundi, kuteleza maungio ya sub kwa ushirikiano, na kuandika nyuma kwa mzunguko wa mawimbi fremu za majibu kwa mpango wa kukamilika.

Kwa kizuizi cha kuandika mada ya majibu kinacholinganisha `Set-Cookie` na kuandika mada ya majibu, kwa kumbukumbu ya muktadha wa kikundi kinachorejesha matumizi ya matokeo ya utoaji wa async ya utambulisho, captcha, na kadhalika ndani ya kikundi kimoja, na kughairi kwa kifizizi vifaa vilivyosalia kazi wakati mteja anapovuta kengele au muda ushikili.

Mifumo ya utawala ya mawasiliano ya mtandaoni iko [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), msingi wa huduma ya HTTP iko [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Mfano wa matumizi

Kuingiza ndani ya `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Kutumia `RpcHandler` na kuweka kama huduma ya HTTP:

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
      // Maungio mengi ndani ya kikundi kimoja humwagana matokeo ya kitoaji kimoja
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Baada ya kutangaza writes_head, inawezekana kuandika kwa usalama mada ya majibu na Cookie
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

// Kuweka kwenye mtandikaji na kuweka vigezo vya usindikaji wa kikundi
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Maelezo ya kuingia

### Utelezaji na muundo wa huduma

- `RpcHandler`: Sifa ya kusambaa vituo vya seva, inayojumuisha `func_meta(func_id)` na `call(ctx, func_id, call_id, arg, tx)` ya async
- `FuncMeta`: Metata za utelezaji za kimahamisha kwa mtiririko, zinajumuisha sehemu za `is_stream`, `writes_head` na `name`, weza kujenga thamani chache kwa `FuncMeta::default()`
- `RpcConfig`: Muundo wa kikomo na muda ushikili wa kikundi, unajumuisha `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` na `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: Kutafuta kikomo cha baite za mwili wa maombi ikijumuisha gharama ya metata
- `RpcService(handler, cfg?)`: Kupaka `RpcHandler` kama `@srv.Service`, kupokea maombi ya `PUT` ya kikundi na kurojesha fremu kwa mzunguko wa mawimbi
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: Idadhi ya milisekundi chache ya muda ushikili wa kusubiri kizuizi cha kuandika mada ya majibu

### Muktadha wa kikundi na kitoaji

- `Ctx(req, extra_li?, resp_headers?)`: Muktadha wa utekelezaji unaozagaliwa kwa maombi mmoja ya kikundi cha HTTP
- `Ctx::extract(key, loader)`: Kwa kiasi kilichowekwa aina `ExtKey[T]`, kutekeleza `loader` mara moja tu ndani ya kikundi kimoja na kuhifadhi matokeo au kosa
- `ExtKey()`: Kuweka kiani chako cha aina ya kitoaji cha kikundi ambacho ni pekee duniani
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: Kusoma mada ya maombi ya msingi, jina la domain, IP ya mteja iliyotafutwa, sifa za maombi na vigezo vya mazingira
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: Kusoma mizigo ya kupanuka ya kikundi kwa baite za aina au jibu la captcha
- `Ctx::resp_headers()`: Kupata seti ya mada ya majibu itakayotumwa baada ya kuzuiliwa kizuizi cha kuandika
- `ClientIp` / `extract_client_ip(ctx)`: Kutoa IP ya mteja iliyoathirika kupitia `@mw.RealIp` au anwani ya upande mwingine, `to_string()` inaioketiwa kuwa nukta
- `SetHeader(ctx)`: Inatoa `set(name, value)` na `append(name, value)` kwa kuandika mada ya majibu
- `SetCookie(ctx)`: Inatoa `set(attr)`, `set_max(name, value, domain?)` na `del(name, domain?)` kwa kuandika `Set-Cookie`

### Fremu za majibu na kutuma kwa mzunguko wa mawimbi

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: Kutuma fremu ya hali ya kushinda na thamani ya kurojeshwa iliyowekwa kwa `icode`
- `FrameTx::send_err(err)`: Kutuma fremu ya kosa la biashara na thamani ya kosa iliyowekwa kwa `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: Kutuma fremu ya hali ya protokoli ya kipekee na kuzuiliwa kizuizi cha kuandika kwa kifizizi
- `FrameTx::release_head()` / `FrameTx::is_closed()`: Kuzuiliwa kizuizi cha kuandika kwa mkono au kutambua kama mteja amevuta kengele
- `StreamTx(tx)`: Mtumiaji wa mzunguko wa mawimbi upandani wa seva unaopaka `FrameTx`, unaoleta `send(item)`, `send_raw(payload)` na `is_closed()`
- `StatusError`: Kosa la hali linachotoka kwenye kitoaji au mantiki ya msaidizi, linajumuisha `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` na `message()`
