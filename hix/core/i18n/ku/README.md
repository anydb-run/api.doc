# hix/core

Rûberek bingehîn a demjimêrê ya RPC ya aliyê serverê ye; berpirsiyar e ku daxwazên komî dekode bike, bangkirinên binî bi awayê hevdem rêk bixe û çarçoveyên bersivê li gorî rêza temamkirinê bi awayê herikbar vegerîne.

Bi rêya astengiya nivîsandina serlêdana bersivê, nivîsandina `Set-Cookie` û serlêdana bersivê hevaheng dike; di konteksta komî de encamên derxistina asînkron ên wek nasname û kodên piştrastkirinê ji bo heman komê ji nû ve bi kar tîne, û dema ku xerîdar têqeliye an dem bi dawî bibe, karên neqediyayî bixweber betal dike.

Ji bo pênaseya protokola ragihandina serhêl, binêre [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire); ji bo bingeha xizmeta HTTP, binêre [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Mînakên bikaranînê

Di `moon.pkg` de biceribîne:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

`RpcHandler` pêk bîne û wê wek xizmeta HTTP girê bide:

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
      // Di heman komê de çend caran bangkirin encama heman derxînerî parve dikin
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Piştî ragihandina writes_head, dikare bi ewlehî serlêdana bersivê û Cookie were nivîsandin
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

// Li routerê girê bide û parametreyên pêvajokirina komî saz bike
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Şiroveya navgînên APIyê

### Rêxistina xizmetê û sazkirin

- `RpcHandler`: Taybetmendiya belavkirina xalên serverê ye; `func_meta(func_id)` û `call(ctx, func_id, call_id, arg, tx)` ya asînkron dihewîne.
- `FuncMeta`: Metadayên statîk ên rêxistina fonksiyonê ne; qadên `is_stream`, `writes_head` û `name` dihewînin û dikarin bi `FuncMeta::default()` bên avakirin.
- `RpcConfig`: Sazkirinên sînorê komî û dema bendê ye; `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` û `head_barrier_timeout_ms` dihewîne.
- `RpcConfig::max_raw_len()`: Sînorê herî zêde yê baytên laşê daxwazê, bi lêçûnên metadayê re, hesab dike.
- `RpcService(handler, cfg?)`: `RpcHandler` wek `@srv.Service` dipêçîne; daxwazên komî yên `PUT` werdigire û çarçoveyan bi awayê herikbar vedigere.
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: Dema bendê ya standard ji bo astengiya nivîsandina serlêdana bersivê bi mîlîçirkeyan.

### Konteksta komî û derxîner

- `Ctx(req, extra_li?, resp_headers?)`: Konteksta pêkanînê ya ku ji bo her daxwaza komî ya HTTP tê parvekirin.
- `Ctx::extract(key, loader)` bi hîleya `ExtKey[T]` ya bi cureyî diyarkirî, di heman komê de `loader` tenê carekê pêk tîne û encam an xeletiyê depo dike.
- `ExtKey()`: Ji bo derxînerên komî hîleyeke cureyê ya bêhempa ya global veqetîne.
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: Serlêdanên daxwaza bingehîn, navê domainê, IP-ya xerîdar a analîzkirî, taybetmendiyên daxwazê û guherbarên hawîrdorê dixwînin.
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: Li gorî cureyê baytê, barê pêvekê yê komî an bersiva kodê piştrastkirinê dixwînin.
- `Ctx::resp_headers()`: Komeke serlêdanên bersivê distîne ku piştî berdana astengiya nivîsandina serlêdanê tên şandin.
- `ClientIp` / `extract_client_ip(ctx)`: IP-ya xerîdar a ku bi `@mw.RealIp` an analîzkirina navnîşana aliyê din hatiye derxistin; `to_string()` wê vediguherîne rêzek karakteran.
- `SetHeader(ctx)`: `set(name, value)` û `append(name, value)` peyda dike da ku serlêdanên bersivê binivîse.
- `SetCookie(ctx)`: `set(attr)`, `set_max(name, value, domain?)` û `del(name, domain?)` peyda dike da ku `Set-Cookie` binivîse.

### Çarçoveyên bersivê û şandina herikbar

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: Çarçoveya rewşa serkeftî û nirxa vegerandina bi `icode` kodkirî dişîne.
- `FrameTx::send_err(err)`: Çarçoveya xeletiya karûbarê û nirxa xeletiyê ya bi `icode` kodkirî dişîne.
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: Çarçoveya rewşa protokola diyarkirî dişîne û astengiya nivîsandina serlêdanê bixweber berdide.
- `FrameTx::release_head()` / `FrameTx::is_closed()`: Astengiya nivîsandina serlêdanê bi destan berdide an kontrol dike ka xerîdar têkiliyê qut kiriye an na.
- `StreamTx(tx)`: Şanderekî herikbar ê serverê ye ku `FrameTx` dipêçe; `send(item)`, `send_raw(payload)` û `is_closed()` peyda dike.
- `StatusError`: Îstîsnaya rewşê ya ku ji aliyê derxîner an lojîka alîkar ve tê avêtin; `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` û `message()` dihewîne.
