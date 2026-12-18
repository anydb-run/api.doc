# hix/core

A `hix` szerveroldali RPC-mag futtatókerete felelős a kötegelt kérések dekódolásáért, az alhívások párhuzamos ütemezéséért és a válaszadományok befejezési sorrend szerinti folyamatos visszaírásáért.

A válaszfejek írási gátján keresztül koordinálja a `Set-Cookie` és a válaszfejek kiírását; a kötegkontextus gyorsítótárával újrahasznosítja az azonosítóadatokat, hitelesítő kódokat és más aszinkron kinyert eredményeket ugyanabban a kötegben, valamint automatikusan megszakítja a be nem fejezett feladatokat, ha az ügyfél elveszíti a kapcsolatot vagy időtúllépés lép fel.

Az éles kommunikációs protokolldefiníció itt található: [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), az HTTP-szolgáltatás alapja pedig itt: [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Használati példa

Importálás a `moon.pkg` fájlban:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Implementálja a `RpcHandler`-t, majd csatolja HTTP-szolgáltatásként:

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
      // Az ugyanabban a kötegben többször végrehajtott hívások megosztják ugyanazt a kinyerő eredményét
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // A writes_head bejelentése után biztonságosan kiírhatók a válaszfejek és a sütik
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

// Csatlakoztatás az útválasztóhoz és a kötegelési paraméterek beállítása
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Interfészmegjegyzések

### Szolgáltatás-ütemezés és -konfiguráció

- `RpcHandler`: a szerveroldali végpontok elosztási interfésze, amely a `func_meta(func_id)` és az aszinkron `call(ctx, func_id, call_id, arg, tx)` függvényt tartalmazza
- `FuncMeta`: a függvények statikus ütemezési metaadatai, amelyek `is_stream`, `writes_head` és `name` mezőket tartalmaznak; alapértelmezett értékek létrehozásához használható a `FuncMeta::default()`
- `RpcConfig`: a kötegelési korlátok és időtúllépések konfigurációja, amely `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` és `head_barrier_timeout_ms` mezőket tartalmaz
- `RpcConfig::max_raw_len()`: kiszámítja a metaadat-terhekkel együtt számított kérés-test maximális bájtkorlátját
- `RpcService(handler, cfg?)`: a `RpcHandler`-t `@srv.Service` típusú szolgáltatássá csomagolja, fogadja a `PUT` típusú kötegelt kéréseket, és folyamatosan adja vissza az adományokat
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: a válaszfejek írási gátjának alapértelmezett várakozási időtúllépése millimásodpercben

### Kötegkontextus és kinyerők

- `Ctx(req, extra_li?, resp_headers?)`: egy HTTP-s kötegelt kéréshez tartozó, megosztott futtatási kontextus
- `Ctx::extract(key, loader)`: az `ExtKey[T]` típusos kulcs alapján egyszer hajtja végre a `loader`-t ugyanabban a kötegben, majd gyorsítótárba menti az eredményt vagy a hibát
- `ExtKey()`: globálisan egyedi, a kötegelt kinyerők típusát azonosító kulcsot rendel
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: leolvassa az alapul szolgáló kérés fejléceit, a domént, a felbontott ügyfél-IP-címet, a kérésattribútumokat és a környezeti változókat
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: a típusbájt alapján olvassa le a kötegelt bővítményadományt vagy a hitelesítő kód válaszát
- `Ctx::resp_headers()`: lekéri a válaszfejek azon gyűjteményét, amelyet az írási gát felszabadítása után küldenek el
- `ClientIp` / `extract_client_ip(ctx)`: kinyeri az `@mw.RealIp` modul vagy a csatlakozó fél címének felbontása alapján meghatározott ügyfél-IP-címet; `to_string()` segítségével sztringgé alakítható
- `SetHeader(ctx)`: biztosítja a `set(name, value)` és az `append(name, value)` módszereket a válaszfejek kiírásához
- `SetCookie(ctx)`: biztosítja a `set(attr)`, a `set_max(name, value, domain?)` és a `del(name, domain?)` módszereket a `Set-Cookie` fejek kiírásához

### Válaszadományok és folyamatos küldés

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: sikeres állapotú adományt, illetve `icode`-kódolt visszatérési értéket küld
- `FrameTx::send_err(err)`: üzleti hibát jelző adományt és `icode`-kódolt hibértéket küld
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: meghatározott protokollállapotú adományt küld, és automatikusan felszabadítja az írási gátat
- `FrameTx::release_head()` / `FrameTx::is_closed()`: kézzel felszabadítja az írási gátat, illetve ellenőrzi, hogy az ügyfél megszakította-e már a kapcsolatot
- `StreamTx(tx)`: a `FrameTx`-t szerveroldali folyamatos küldőként csomagolja, és biztosítja a `send(item)`, a `send_raw(payload)` és az `is_closed()` módszereket
- `StatusError`: a kinyerők vagy a segédlogika által kiváltott állapotkivétel, amely tartalmazza a `Status(@wire.State, Bytes)` típust, valamint a `from_state(state)`, a `with_payload(state, val)` és a `message()` módszereket
