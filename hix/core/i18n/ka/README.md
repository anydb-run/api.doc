# hix/core

`hix` სერვერული RPC-ის ძირითადი სარუნტინო გარემო; პასუხისმგებელია პაკეტური მოთხოვნების დეკოდირებაზე, ქვემოწოდებების პარალელურ განრიგებაზე და დასრულების მიხედვით პასუხის ჩარჩოების ნაკადურ დაბრუნებაზე.

პასუხის თავსართის წერის ბარიერით აკოორდინირებს `Set-Cookie`-ისა და თავსართების ჩაწერას; პაკეტური კონტექსტის ქეშით ირეკავს იმავე პაკეტში ასინქრონულად მოპოვებულ შედეგებს — იდენტიფიკაციას, დადასტურების კოდს და სხვა მონაცემებს; კლიენტის გაწყვეტის ან დროის ამოწურვისას ავტომატურად აუქმებს დაუსრულებელ დავალებებს.

ონლაინ კომუნიკაციის პროტოკოლის განმარტება იხილეთ [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire)-ში, HTTP სერვისის საფუძველი — [http/srv](https://github.com/anydb-run/api/tree/main/http/srv)-ში.

## გამოყენების მაგალითი

`moon.pkg`-ში ჩართება:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

`RpcHandler`-ის განხორციელება და HTTP სერვისად დაბამა:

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
      // იმავე პაკეტში მრავალგზის მოწოდებები იზიარებენ ერთსა და იმავე ექსტრაქტორის შედეგს
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // writes_head-ის დეკლარირების შემდეგ უსაფრთხოდ შეგიძლიათ ჩაწეროთ პასუხის თავსართი და Cookie-ები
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

// დაბამა როუტერზე და პაკეტური დამუშავების პარამეტრების დაცადება
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## ინტერფეისის აღწერა

### სერვისის განრიგება და კონფიგურაცია

- `RpcHandler`: სერვერული წერტილის დისპეტირების მახასიათებელი; მოიცავს `func_meta(func_id)`-სა და ასინქრონულ `call(ctx, func_id, call_id, arg, tx)`-ს
- `FuncMeta`: ფუნქციის სტატიკური განრიგის მეტამონაცემები; შეიცავს `is_stream`, `writes_head` და `name` ველებს; დეფოლტური მნიშვნელობის შესაქმნელად გამოიყენება `FuncMeta::default()`
- `RpcConfig`: პაკეტური შეზღუდვებისა და დროის ამოწურვის კონფიგურაცია; მოიცავს `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` და `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: მითვლებს მოთხოვნის სხეულის მაქსიმალურ ბაიტურ ზომას მეტამონაცემების დატვირთვის გათვალისწინებით
- `RpcService(handler, cfg?)`: `RpcHandler`-ს ალამინებს `@srv.Service`-ად; იღებს `PUT` პაკეტურ მოთხოვნებს და ნაკადურად აბრუნებს ჩარჩოებს
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: პასუხის თავსართის წერის ბარიერის დეფოლტური დალოდების დრო მილიწამებში

### პაკეტური კონტექსტი და ექსტრაქტორი

- `Ctx(req, extra_li?, resp_headers?)`: ერთი HTTP პაკეტური მოთხოვნისთვის საერთო შესრულების კონტექსტი
- `Ctx::extract(key, loader)`: ტიპიანი გასაღებით `ExtKey[T]` იმავე პაკეტში მხოლოდ ერთხელ ასრულებს `loader`-ს და ქეშში ინახავს შედეგს ან შეცდომას
- `ExtKey()`: ალوكაცია გლობალურად უნიკალური პაკეტური ექსტრაქტორის ტიპის გასაღების
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: კითხავს საბაზისო მოთხოვნის თავსართებს, დომენს, დადგენილ კლიენტის IP-ს, მოთხოვნის ატრიბუტებსა და გარემოს ცვლადებს
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: ტიპის ბაიტების მიხედვით კითხავს პაკეტურ დამატებით ტვირთს ან დადასტურების კოდის პასუხს
- `Ctx::resp_headers()`: იღებს პასუხის თავსართების ნაკრებს, რომლებიც გაიგზავნება წერის ბარიერის გათავისუფლების შემდეგ
- `ClientIp` / `extract_client_ip(ctx)`: ამოიღებს კლიენტის IP-ს, რომელიც მიღებულია `@mw.RealIp`-ის ან მოპირდაპირე მხარის მისამართის გადამუშავების შედეგად; `to_string()` გარდაქმნის მას სტრიქონად
- `SetHeader(ctx)`: უზრუნველყოფს `set(name, value)`-სა და `append(name, value)`-ს პასუხის თავსართის ჩასაწერად
- `SetCookie(ctx)`: უზრუნველყოფს `set(attr)`, `set_max(name, value, domain?)` და `del(name, domain?)` მეთოდებს `Set-Cookie`-ის ჩასაწერად

### პასუხის ჩარჩოები და ნაკადური გაგზავნა

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: აგზავნის წარმატების მდგომარეობის ჩარჩოსა და `icode`-ით კოდირებულ დაბრუნებულ მნიშვნელობას
- `FrameTx::send_err(err)`: აგზავნის ბიზნესშეცდომის ჩარჩოსა და `icode`-ით კოდირებულ შეცდომის მნიშვნელობას
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: აგზავნის პროტოკოლის მითითებული მდგომარეობის ჩარჩოს და ავტომატურად ათავისუფლებს წერის ბარიერს
- `FrameTx::release_head()` / `FrameTx::is_closed()`: ხელით ათავისუფლებს წერის ბარიერს ან ამოწმებს, წყვეტილია თუ არა კლიენტის კავშირი
- `StreamTx(tx)`: `FrameTx`-ის სერვერული ნაკადური გადამცემი; უზრუნველყოფს `send(item)`, `send_raw(payload)` და `is_closed()` მეთოდებს
- `StatusError`: ექსტრაქტორის ან დამხმარე ლოგიკის მიერ წარმოქმნილი მდგომარეობითი გამონაკლისი; მოიცავს `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` და `message()`
