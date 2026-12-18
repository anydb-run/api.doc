# hix/core

`hix`-ի սերվերային RPC-ի հիմնական ռունտայմն է, որը պատասխանատու է խմբային հարցումների ապակոդավորման, ենթականչերի համաժամանակյա կարգավորման և պատասխանի կադրերի՝ ավարտման հերթականությամբ հոսքային գրման համար։

Պատասխանի գլխի գրման պատնեշի միջոցով համաժամանակացնում է `Set-Cookie`-ի և պատասխանի գլխերի գրումները, խմբային համատեքստի քեշի միջոցով վերօգտագործում նույն խմբում անձնագրման, ստուգման կոդերի և այլ տվյալների ասինխրոն քաղման արդյունքները, ինչպես նաև հաճախորդի կապի խզման կամ ժամանակի սպառման դեպքում ավտոմատ չեղարկում չավարտված առաջադրանքները։

Առցանց հաղորդակցության արձանագրության սահմանումը տե՛ս [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), HTTP ծառայության հիմքը՝ [http/srv](https://github.com/anydb-run/api/tree/main/http/srv)։

## Օգտագործման օրինակ

Ներմուծեք `moon.pkg`-ում՝

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Իրականացրեք `RpcHandler`-ը և կապեք այն որպես HTTP ծառայություն՝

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
      // Նույն խմբում բազմաթիվ կանչերը կիսվում են միևնույն քաղիչի արդյունքով
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // writes_head հայտարարելուց հետո կարելի է ապահով կերպով գրել պատասխանի գլխերն ու Cookie-ները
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

// Կապեք ռուտերին և կարգավորեք խմբային մշակման պարամետրերը
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Միջերեսի նկարագրություն

### Ծառայության կարգավորում և կառավարում

- `RpcHandler`․ սերվերային կետերի բաշխման բնութագիրը, որը ներառում է `func_meta(func_id)`-ն ու ասինխրոն `call(ctx, func_id, call_id, arg, tx)`-ը
- `FuncMeta`․ ֆունկցիայի ստատիկ կարգավորման մետատվյալները, որոնք ներառում են `is_stream`, `writes_head` և `name` դաշտերը, կարելի է կառուցել ենթադրյալ արժեքներ՝ օգտագործելով `FuncMeta::default()`-ը
- `RpcConfig`․ խմբային սահմանափակումների և ժամանակի սահմանափակման կարգավորումները, որոնք ներառում են `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` և `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`․ հաշվարկում է հարցման մարմնի բայթերի առավելագույն երկարությունը՝ հաշվի առնելով մետատվյալների ծախսերը
- `RpcService(handler, cfg?)`․ փաթեթավորում է `RpcHandler`-ը որպես `@srv.Service`, ընդունում `PUT` խմբային հարցումներ և հոսքային կերպով վերադարձնում կադրերը
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`․ պատասխանի գլխի գրման պատնեշի ենթադրյալ սպասման ժամանակը միլիվայրկյաններով

### Խմբային համատեքստ և քաղիչներ

- `Ctx(req, extra_li?, resp_headers?)`․ մեկ HTTP խմբային հարցման համար կիսվող կատարման համատեքստ
- `Ctx::extract(key, loader)`․ տեսակավորված `ExtKey[T]` բանալու համար նույն խմբում միայն մեկ անգամ կատարում է `loader`-ը և քեշում արդյունքը կամ սխալը
- `ExtKey()`․ հատկացնում է համաշխարհային միակ խմբային քաղիչի տեսակի բանալի
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`․ կարդում են հիմքում գտնվող հարցման գլխերը, դոմենը, վերլուծված հաճախորդի IP-ն, հարցման հատկանիշները և միջավայրի փոփոխականները
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`․ տեսակի բայթերով կարդում են խմբային ընդլայնման բեռը կամ ստուգման կոդի պատասխանը
- `Ctx::resp_headers()`․ ստանում է պատասխանի գլխերի հավաքածուն, որը կուղարկվի գրման պատնեշի ազատումից հետո
- `ClientIp` / `extract_client_ip(ctx)`․ քաղում է `@mw.RealIp`-ի կամ հակառակ կողմի հասցեի վերլուծման միջոցով ստացված հաճախորդի IP-ն, `to_string()`-ը այն վերածում է տեքստի
- `SetHeader(ctx)`․ ապահովում է `set(name, value)` և `append(name, value)` մեթոդները՝ պատասխանի գլխերում գրելու համար
- `SetCookie(ctx)`․ ապահովում է `set(attr)`, `set_max(name, value, domain?)` և `del(name, domain?)` մեթոդները՝ `Set-Cookie` գրելու համար

### Պատասխանի կադրեր և հոսքային ուղարկում

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`․ ուղարկում է հաջողության վիճակի կադր և `icode`-ով կոդավորված վերադարձի արժեքը
- `FrameTx::send_err(err)`․ ուղարկում է գործարար սխալի կադր և `icode`-ով կոդավորված սխալի արժեքը
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`․ ուղարկում է նշված արձանագրության վիճակի կադր՝ ավտոմատ ազատելով գրման պատնեշը
- `FrameTx::release_head()` / `FrameTx::is_closed()`․ ձեռքով ազատում է գրման պատնեշը կամ ստուգում, թե արդյոք հաճախորդը խզել է կապը
- `StreamTx(tx)`․ փաթեթավորում է `FrameTx`-ը՝ սերվերային հոսքային ուղարկիչ ստեղծելով, և ապահովում է `send(item)`, `send_raw(payload)` և `is_closed()` մեթոդները
- `StatusError`․ քաղիչի կամ օժանդակ տրամաբանության կողմից նետվող վիճակային բացառություն, որը ներառում է `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` և `message()`
