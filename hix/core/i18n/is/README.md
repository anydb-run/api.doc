# hix/core

Kjarnakerfi `hix` RPC-þjónustunnar, sem afkóðar hófbíðningar, skipuleggir undirkall samhliða og skrifar svararamma sem streymi í fullkomnum röð.

Samstillir `Set-Cookie` og svöruhaus með skrifvarnarmiðlun, endurnýtir ósamhliða útdráttarniðurstöður eins og auðkenning og staðfestingarkóða með hófsamhengisgeymslu og hættir sjálfkrafa ókláruðum verkefnum þegar viðskiptavinntenging brotnar eða biðtími rennur út.

Skilgreining á samskiptasamskiptum á netinu er í [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), en grunnur HTTP-þjónustunnar er í [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Notkunardæmi

Innleiðið í `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Útfærið `RpcHandler` og festið sem HTTP-þjónustu:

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
      // Fjölbærar kall innan sama hóps deila niðurstöðu sömu útdráttaraðila
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Eftir að writes_head er lýst má örugglega skrifa í svöruhaus og Cookie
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

// Festið við beinileiðara og stillið hófmeðferðarstikur
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Skýring á viðmótum

### Stöðufærsla og stilling þjónustunnar

- `RpcHandler`: einkenni dreifingar þjónustuaða, sem inniheldur `func_meta(func_id)` og ósamhliða `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: kyrrstæðar upplýsingar um stöðufærslu falla, með sviðunum `is_stream`, `writes_head` og `name`; sjálfgefin gildi má búa til með `FuncMeta::default()`
- `RpcConfig`: stillingar fyrir hópmarkmörk og biðtíma, þar á meðal `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` og `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: reiknar hámarksstærð beiðnilykkju í bytes, þar á meðal yfirbyggingarkostnað
- `RpcService(handler, cfg?)`: vefur `RpcHandler` inn í `@srv.Service`, tekur við `PUT`-hófbíðningum og skilar rammum sem streymi
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: sjálfgefinn biðtími í ms fyrir skrifvarnarmiðlun í svöruhaus

### Hófsamhengi og útdráttaraðilar

- `Ctx(req, extra_li?, resp_headers?)`: framkvæmdarsamhengi sem deilt er milli allra bíðna í einni HTTP-hófbíð
- `Ctx::extract(key, loader)`: keyrir `loader` aðeins einu sinni innan sama hóps fyrir tegundarbundinn lykil `ExtKey[T]` og geymir niðurstöðu eða villu
- `ExtKey()`: úthlutar alheimslega einstakan lykil fyrir tegund hóf-útdráttaraðila
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: lesa undirliggjandi beiðnihaus, netheiti, greindan IP-tölu viðskiptavinar, beiðnieiginleika og umhverfisbreytur
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: lesa hóf-aðaukslegu eða svar við staðfestingarkóða eftir tegundarbyte
- `Ctx::resp_headers()`: fá safn svöruhausanna sem send verða eftir að skrifvarnarmiðlunin er leyst
- `ClientIp` / `extract_client_ip(ctx)`: draga út IP-tölu viðskiptavinar eftir `@mw.RealIp` eða greiningu á gegnilitölu; `to_string()` breytir henni í streng
- `SetHeader(ctx)`: veitir `set(name, value)` og `append(name, value)` til að skrifa í svöruhaus
- `SetCookie(ctx)`: veitir `set(attr)`, `set_max(name, value, domain?)` og `del(name, domain?)` til að skrifa `Set-Cookie`

### Svörramma og streymissending

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: senda ramma með góðri stöðu og afturkölluðu gildi kóðaðu með `icode`
- `FrameTx::send_err(err)`: senda ramma með viðskiptavillu og villugildi kóðaðu með `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: senda ramma með tilteknum samskiptastöðu og leysa sjálfkrafa skrifvarnarmiðlunina
- `FrameTx::release_head()` / `FrameTx::is_closed()`: leysa skrifvarnarmiðlunina handvirkt eða athuga hvort tenging við viðskiptavin hafi brotnað
- `StreamTx(tx)`: vefur `FrameTx` sem streymissendar á þjónustu, með `send(item)`, `send_raw(payload)` og `is_closed()`
- `StatusError`: stöðuundantekning sem útdráttaraðili eða hjálparforrit sendir frá sér; inniheldur `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` og `message()`
