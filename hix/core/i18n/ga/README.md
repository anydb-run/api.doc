# hix/core

`hix` Runtáim bhunúsach RPC an fhreastalaí, atá freagrach as iarratais bhaisc a dhíchódú, glaochacha fo-thaobhacha a sceidealú go comhuaineach, agus frámaí freagartha a scríobh ar ais mar shruth de réir ord a gcomhlíonta.

Trí bhacainn scríbhneoireachta ceannfhreagartha, comhordóidh sé scríobh `Set-Cookie` agus ceannfhreagartha; trí thaisce comhthéacsais bhaisc, athúsáidh sé torthaí tarraingthe asionchrónacha amhail aitheantas agus cóid fíordheimhnithe laistigh den bhaisc chéanna, agus cuirfidh sé deireadh go huathoibríoch le hoibreacha neamhchríochnaithe má bhrisfidh an cliant nó má sháraítear an t-am teoranta.

Féach [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) le haghaidh sainmhínithe an phrotacail chumarsáide ar líne, agus [http/srv](https://github.com/anydb-run/api/tree/main/http/srv) le haghaidh bonn seirbhíse HTTP.

## Sampla úsáide

I `moon.pkg`, tabhair isteach:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Cuir `RpcHandler` i bhfeidhm agus ceangail é mar sheirbhís HTTP:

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
      // Roinneann glaocháin iolracha sa bhaisc chéanna an toradh céanna ón tarrainteoir
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Tar éis `writes_head` a fhógairt, is féidir ceannfhreagartha agus Cookie a scríobh go sábháilte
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

// Ceangail don ródóir agus socraigh na paraiméadair bhaisc
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Míniú ar an gcomhéadan

### Sceidealú agus socrú na seirbhíse

- `RpcHandler`: saintréith dháileadh pointí deiridh an fhreastalaí, lena n-áirítear `func_meta(func_id)` agus `call(ctx, func_id, call_id, arg, tx)` asionchrónach
- `FuncMeta`: sonraíochtaí statacha sceidealaithe feidhme, lena n-áirítear na réimsí `is_stream`, `writes_head` agus `name`; is féidir luach réamhshocraithe a chruthú le `FuncMeta::default()`
- `RpcConfig`: socrúcháin maidir le teorainneacha baisc agus ama teoranta, lena n-áirítear `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` agus `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: ríomh an uasteorainn bhaitheach do chorp an iarratais, lena n-áirítear an barrachas sonraíochtaí
- `RpcService(handler, cfg?)`: `RpcHandler` a phacáil mar `@srv.Service`, ag glacadh le hiarratais bhoilc `PUT` agus ag filleadh frámaí i sruth
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: An t-am teorainn réamhshocraithe i milliseicindí chun fanacht le bacainn scríobh na mbarrfhreagraí

### Comhthéacs boilc agus meaisíní tarrtháite

- `Ctx(req, extra_li?, resp_headers?)`: An comhthéacs feidhmithe atá in roinnte ag iarraidh boilc HTTP aonair
- `Ctx::extract(key, loader)`: De réir eochair theibhrite `ExtKey[T]`, rítear `loader` uair amháin sa bhallach céanna agus stóráltar an toradh nó an earráid i gcaché
- `ExtKey()`: Eochair chineáil meaisín tarrtháite boilc uathúil dhomhanda a leithdháileadh
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: Barrfhreagraí bunaidh an iarratais, an t-ainm fearainn, IP an chliaint tar éis é a réiteach, airíonna an iarratais agus athróga timpeallachta a léamh
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: Luchta leathnaithe boilc nó freagra captcha a léamh de réir baiteanna cineáil
- `Ctx::resp_headers()`: Bailiúchán na mbarrfhreagraí a sheolfar tar éis an bhacainn scríobh a scaoileadh a fháil
- `ClientIp` / `extract_client_ip(ctx)`: IP an chliaint a tharraingt, tar éis é a réiteach le `@mw.RealIp` nó ón seoladh péire eile; a aistriú go teacsleathan le `to_string()`
- `SetHeader(ctx)`: `set(name, value)` agus `append(name, value)` a sholáthar chun barrfhreagraí a scríobh
- `SetCookie(ctx)`: `set(attr)`, `set_max(name, value, domain?)` agus `del(name, domain?)` a sholáthar chun `Set-Cookie` a scríobh

### Frámaí freagartha agus seoladh sruthaithe

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: Fráma stádais rathacha a sheoladh in éineacht leis an luach ar ais a chódáil le `icode`
- `FrameTx::send_err(err)`: Fráma earráide gnó a sheoladh in éineacht leis an luach earráide a chódáil le `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: Fráma stádais phrótacail shonraithe a sheoladh agus an bhacainn scríobh a scaoileadh go huathoibríoch
- `FrameTx::release_head()` / `FrameTx::is_closed()`: An bhacainn scríobh a scaoileadh de láimh nó a sheiceáil an bhfuil an cliant scartha cheana féin
- `StreamTx(tx)`: Seoltóir sruthaithe ar thaobh an fhreastalaí a phacáil timpeall `FrameTx`, a sholáthraíonn `send(item)`, `send_raw(payload)` agus `is_closed()`
- `StatusError`: Eisceacht stádais a thosaíonn meaisín tarrtháite nó loighic chabhrach, lena n-áirítear `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` agus `message()`
