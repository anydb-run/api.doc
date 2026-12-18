# hix/core

`hix`-palvelimen RPC:n ydinkäyttöaika, joka vastaa eräpyyntöjen dekoodauksesta, alikutsujen rinnakkaisaikataulutuksesta ja vastausten suoratoistoittaisesta kirjoittamisesta takaisin suoritusjärjestyksessä.

Koordinoi `Set-Cookie`-komentojen ja vastausten päällysteiden kirjoittamisen kirjoitusesteen avulla, käyttää erätaulukoita jakamaan samassa erässä asynkronisesti poimittuja tunniste-, vahvistuskoodi- ja muita tuloksia sekä keskeyttää automaattisesti suorittamatta jääneet tehtävät, kun asiakas katkaisee yhteyden tai aika ylittyy.

Verkossa käytettävän viestintäprotokollan määrittely on osoitteessa [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) ja HTTP-palvelimen perusrakenne osoitteessa [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Käyttöesimerkki

Tuonti tiedostoon `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Toteuta `RpcHandler` ja liitä se HTTP-palvelimeksi:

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
      // Saman erän sisällä useat kutsut jakavat saman poimintutuloksen
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Kun writes_head on määritetty, vastausten päällysteet ja evästeet voidaan kirjoittaa turvallisesti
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

// Liitä reitittimeen ja määritä eräkäsittelyparametrit
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Rajapintaselostus

### Palvelimen aikataulutus ja määritykset

- `RpcHandler`: palvelinpään jakeluominaisuus, johon kuuluvat `func_meta(func_id)` ja asynkroninen `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: funktion staattinen aikataulutustieto, jossa ovat kentät `is_stream`, `writes_head` ja `name`; oletusarvo luodaan komennolla `FuncMeta::default()`
- `RpcConfig`: eräkäsittelyn rajoitukset ja aikakatkaisumääritykset, joihin kuuluvat `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` ja `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: laskee pyynnön kappaleen enimmäispituuden baitteina, metatietojen lisäkustannukset mukaan lukien
- `RpcService(handler, cfg?)`: käärii `RpcHandler`-olion `@srv.Service`-palvelimeksi, joka vastaanottaa `PUT`-eräpyyntöjä ja palauttaa kehykset suoratoistona
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: vastausten päällysteiden kirjoitusesteen oletusaikakatkaisu millisekunteina

### Erätaulukot ja poimijat

- `Ctx(req, extra_li?, resp_headers?)`: yhden HTTP-eräpyynnön yhteinen suoritusympäristö
- `Ctx::extract(key, loader)`: tyypillistetyn avaimen `ExtKey[T]` perusteella suorittaa `loader`-toiminnon vain kerran samassa erässä ja tallentaa tuloksen tai virheen välimuistiin
- `ExtKey()`: varaa globaalisti yksilöllisen eräpoimijan tyypin avaimen
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: lue alimman tason pyyntöotsakkeet, verkkotunnus, analysoitu asiakkaan IP-osoite, pyynnön ominaisuudet ja ympäristömuuttujat
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: lue tyypin mukaisesti erillisiä laajennetun kuorman bittivirtaa tai CAPTCHA-vastauksia
- `Ctx::resp_headers()`: hae vastausotsakkeiden joukon, joka lähetetään kirjoitusbarjäärin vapauttamisen jälkeen
- `ClientIp` / `extract_client_ip(ctx)`: poimi asiakkaan IP-osoite, joka on analysoitu `@mw.RealIp`-välittäjän tai vastapuolen osoitteen kautta; `to_string()` muuntaa sen merkkijonoksi
- `SetHeader(ctx)`: tarjoaa `set(name, value)` ja `append(name, value)` -toiminnot vastausotsakkeiden kirjoittamiseen
- `SetCookie(ctx)`: tarjoaa `set(attr)`, `set_max(name, value, domain?)` ja `del(name, domain?)` -toiminnot `Set-Cookie`-otsakkeen kirjoittamiseen

### Vastauskehykset ja suoratoistolähetys

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: lähetä onnistumistilan kehys ja `icode`-koodattu palautusarvo
- `FrameTx::send_err(err)`: lähetä liiketoimintavirheen kehys ja `icode`-koodattu virhearvo
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: lähetä määritetty protokollatilan kehys ja vapauta kirjoitusbarjääri automaattisesti
- `FrameTx::release_head()` / `FrameTx::is_closed()`: vapauta kirjoitusbarjääri manuaalisesti tai tarkista, onko asiakas katkennut
- `StreamTx(tx)`: kapseloi `FrameTx`:n palvelimen suoratoistolähettimeksi, tarjoa `send(item)`, `send_raw(payload)` ja `is_closed()`
- `StatusError`: poimija tai apuloogiikka heittämiä tilapoikkeuksia, sisältää `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` ja `message()`
