# hix/core

`hix` servera RPC pamata izpildlaiks, kas atbild par partiju pieprasījumu dekodēšanu, paralēlu apakšzvānu plānošanu un atbilšu kadru straumveida atpakaļrakstīšanu pabeigšanas secībā.

Ar atbildes galviņu rakstīšanas barjeru tiek koordinēta `Set-Cookie` un atbildes galviņu ierakstīšana; ar partiju konteksta kešatmiņu tiek atkārtoti izmantota tās pašas partijas identitātes, verifikācijas kodu un citu asinhroni iegūto rezultātu vērtība, savukārt, klientam pārtraucot savienojumu vai beidzoties termiņam, nepabeigtie uzdevumi tiek automātiski anulēti.

Tiešsaistes saziņas protokola definīcija skatāma [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), HTTP pakalpojuma pamats — [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Lietošanas piemērs

Ievietojiet `moon.pkg` failā:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Reālizējiet `RpcHandler` un piesaistiet to kā HTTP pakalpojumu:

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
      // Vairāki zvani tajā pašā partijā koplieto viena un tā paša ekstraktora rezultātu
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Pēc `writes_head` deklarēšanas var droši rakstīt atbildes galviņas un sīkfailus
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

// Piesaistiet maršrutētājam un konfigurējiet partiju apstrādes parametrus
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Saskarnes apraksts

### Pakalpojuma plānošana un konfigurācija

- `RpcHandler`: servera galapunktu izplatīšanas raksturlielums, kas ietver `func_meta(func_id)` un asinhrono `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: funkcijas statiskie plānošanas metadati, kas satur laukus `is_stream`, `writes_head` un `name`; noklusējuma vērtību var izveidot ar `FuncMeta::default()`
- `RpcConfig`: partiju ierobežojumu un termiņu konfigurācija, kas ietver `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` un `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: aprēķina pieprasījuma ķermeņa maksimālo baitu skaitu, ieskaitot metadatu papildu apjomu
- `RpcService(handler, cfg?)`: ietērpj `RpcHandler` kā `@srv.Service`, pieņem `PUT` partiju pieprasījumus un straumveidā atgriež kadrus
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: noklusējuma gaidīšanas termiņš milisekundēs atbildes galviņu rakstīšanas barjerai

### Partiju konteksts un ekstraktori

- `Ctx(req, extra_li?, resp_headers?)`: izpildes konteksts, ko koplieto viens HTTP partiju pieprasījums
- `Ctx::extract(key, loader)`: pēc tipētas atslēgas `ExtKey[T]` vienā partijā vienreiz izpilda `loader` un kešatmiņā saglabā rezultātu vai kļūdu
- `ExtKey()`: piešķir globāli unikālu partiju ekstraktora tipa atslēgu
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: lasa zemāka līmeņa pieprasījuma galviņas, domēna vārdu, analizēto klienta IP adresi, pieprasījuma atribūtus un vides mainīgos
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: pēc tipa baitiem nolasa partiju paplašinājuma lietderīgo slodzi vai verifikācijas kodu atbildi
- `Ctx::resp_headers()`: iegūst atbildes galviņu kopumu, kas tiks nosūtīts pēc rakstīšanas barjeras atbrīvošanas
- `ClientIp` / `extract_client_ip(ctx)`: iegūst klienta IP adresi, kas noteikta ar `@mw.RealIp` vai analizējot pretējās puses adresi; ar `to_string()` to var pārvērst par virkni
- `SetHeader(ctx)`: nodrošina `set(name, value)` un `append(name, value)` atbildes galviņu ierakstīšanai
- `SetCookie(ctx)`: nodrošina `set(attr)`, `set_max(name, value, domain?)` un `del(name, domain?)` funkcijas `Set-Cookie` ierakstīšanai

### Atbilžu kadri un straumveida nosūtīšana

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: nosūta veiksmes statusa kadru un ar `icode` kodētu atgriešanas vērtību
- `FrameTx::send_err(err)`: nosūta lietišķās kļūdas kadru un ar `icode` kodētu kļūdas vērtību
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: nosūta norādītā protokola statusa kadru un automātiski atbrīvo rakstīšanas barjeru
- `FrameTx::release_head()` / `FrameTx::is_closed()`: manuāli atbrīvo rakstīšanas barjeru vai pārbauda, vai klienta savienojums ir pārtraukts
- `StreamTx(tx)`: ietērpj `FrameTx` kā servera straumveida nosūtītāju, nodrošinot `send(item)`, `send_raw(payload)` un `is_closed()`
- `StatusError`: ekstraktora vai palīglogikas izraisīts statusa izņēmums, kas satur `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` un `message()`
