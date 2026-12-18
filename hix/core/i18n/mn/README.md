# hix/core

`hix` серверийн RPC-ийн үндсэн ажиллагааны орчин нь багцлан ирсэн хүсэлтүүдийг тайлж, дэд дуудлагыг зэрэгцүүлэн зохицуулан, дууссан дарааллаар нь хариуны фреймүүдийг урсгал байдлаар буцаан бичихийг хариуцна.

Хариуны толгойн бичих саагаар `Set-Cookie` болон хариуны толгойн бичлэгийг зохицуулж, багцын контекстийн буферээр ижил багцын доторх таних мэдээлэл, баталгаажуулалтын код зэрэг асинхрон татан авсан үр дүнг дахин ашиглаж, клиент холбоогоо тасалтах эсвэл хугацаа нь дуусахад гүйцээгүй даалгавруудыг автоматаар цуцална.

Онлайн харилцааны протоколын тодорхойлолт [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire)-д, HTTP серверийн суурь бүтэц [http/srv](https://github.com/anydb-run/api/tree/main/http/srv)-д тус тус бичигдсэн.

## Хэрэглээний жишээ

`moon.pkg`-д холбоно:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

`RpcHandler`-ийг хэрэгжүүлээд HTTP серверт холбоно:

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
      // Ижил багцын дотор хэд хэдэн удаа дуудлахад нэг татан авагчийн үр дүнг хуваалцана
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // writes_head зарласны дараа хариуны толгой болон Cookie-г аюулгүй бичиж болно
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

// Рүүтерт холбож, багцлах тохиргоог тохируулна
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Интерфейсийн тайлбар

### Серверийн зохицуулалт ба тохиргоо

- `RpcHandler`: серверийн цэгүүдийг тархах шинж чанарыг тодорхойлно. `func_meta(func_id)` болон асинхрон `call(ctx, func_id, call_id, arg, tx)`-ийг агуулна.
- `FuncMeta`: функцийн статик зохицуулалтын метадата. `is_stream`, `writes_head`, `name` талбаруудыг агуулдаг бөгөөд `FuncMeta::default()`-ээр анхдагч утга бүтээж болно.
- `RpcConfig`: багцлах хязгаар болон хугацааны тохиргоо. `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms`, `head_barrier_timeout_ms`-ийг агуулна.
- `RpcConfig::max_raw_len()`: метадатагийн зардлыг оруулан тооцсон хүсэлтийн биеийн байтын дээд хязгаарыг тооцоолно.
- `RpcService(handler, cfg?)`: `RpcHandler`-ийг `@srv.Service` болгон ороолно. `PUT` аргаар ирсэн багцлан хүсэлтийг хүлээн авч, фреймүүдийг урсгал байдлаар буцаана.
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: хариуны толгойн бичих сааг хүлээх анхдагч хугацааг миллисекундаар илэрхийлнэ.

### Багцын контекст ба татан авагч

- `Ctx(req, extra_li?, resp_headers?)`: нэг HTTP багцлан хүсэлтийн хувьд хуваалцдаг гүйцэтгэх контекст.
- `Ctx::extract(key, loader)`: төрөвлөсөн `ExtKey[T]` түлхүүрээр ижил багцын дотор `loader`-ийг зөвхөн нэг удаа гүйцэтгэж, үр дүн эсвэл алдааг буферлэнэ.
- `ExtKey()`: глобал хэмжээнд давтагдашгүй багцын татан авагчийн төрлийн түлхүүр гаргана.
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: суурь хүсэлтийн толгой, домэйн нэр, задлан шинжилсэн клиентийн IP, хүсэлтийн шинж чанар болон орчны хувьсагчдыг уншина.
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: төрлийн байтаар багцын нэмэлт ачаалал эсвэл баталгаажуулалтын кодын хариуг уншина.
- `Ctx::resp_headers()`: бичих саа суллагдсаны дараа илгээх хариуны толгойн цуглуулгыг авна.
- `ClientIp` / `extract_client_ip(ctx)`: `@mw.RealIp` эсвэл холбогчийн хаягаар задлан гаргасан клиентийн IP-ийг татан авна. `to_string()`-ээр мөр болгон хувиргана.
- `SetHeader(ctx)`: хариуны толгой бичих `set(name, value)` болон `append(name, value)` функцийг санал болгоно.
- `SetCookie(ctx)`: `Set-Cookie` бичих `set(attr)`, `set_max(name, value, domain?)`, `del(name, domain?)` функцийг санал болгоно.

### Хариуны фрейм ба урсгал байдлаар илгээх

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: амжилттай төлөвийн фрейм болон `icode`-оор кодчилсон буцаах утгыг илгээнэ.
- `FrameTx::send_err(err)`: бизнесийн алдрын фрейм болон `icode`-оор кодчилсон алдрын утгыг илгээнэ.
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: тодорхойлсон протоколын төлөвийн фреймийг илгээж, бичих сааг автоматаар суллах болно.
- `FrameTx::release_head()` / `FrameTx::is_closed()`: бичих сааг гараар суллах эсвэл клиент холбоогоо тасалсан эсэхийг шалгана.
- `StreamTx(tx)`: `FrameTx`-ийг ороосон серверийн урсгал илгээгч. `send(item)`, `send_raw(payload)`, `is_closed()` функцийг санал болгоно.
- `StatusError`: татан авагч эсвэл туслах логикийн шалтгаанаар үүсэх төлөвийн хэвийн бус байдал. `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)`, `message()`-ийг агуулна.
