# hix/core

Serverový jádrový RPC runtime pro `hix` – dekoduje dávkové požadavky, souběžně dispečuje podvolání a proudově zapisuje zpět rámy odpovědi v pořadí dokončení.

Koordinuje zápis `Set-Cookie` a hlaviček odpovědi pomocí zápisové bariéry hlaviček, v rámci téže dávky znovu využívá asynchronní výsledky extrakce (identita, captcha aj.) prostřednictvím mezipaměti dávkového kontextu a při odpojení klienta nebo vypršení časového limitu automaticky zruší nedokončené úlohy.

Definici protokolu online komunikace najdete v [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), základ HTTP služby v [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Příklad použití

Import do `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Implementace `RpcHandler` a registrace jako HTTP služby:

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
      // Více volání ve stejné dávce sdílí výsledek téhož extraktoru
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Po deklaraci writes_head lze bezpečně zapisovat hlavičky odpovědi i Cookies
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

// Registrace do routeru a nastavení parametrů dávkování
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Popis rozhraní

### Dispečink a konfigurace služby

- `RpcHandler`: trait pro distribuci serverových endpointů, obsahuje `func_meta(func_id)` a asynchronní `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: statická metaudata dispečingu funkce, obsahuje pole `is_stream`, `writes_head` a `name`, výchozí hodnotu vytvoříte přes `FuncMeta::default()`
- `RpcConfig`: konfigurace omezení dávek a časových limitů, obsahuje `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` a `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: vypočítá horní hranici velikosti požadavkového těla včetně přirážky za metadata
- `RpcService(handler, cfg?)`: zabalí `RpcHandler` do `@srv.Service`, přijímá `PUT` dávkové požadavky a proudově vrací rámy
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: výchozí časový limit čekání zápisové bariéry hlaviček odpovědi v milisekundách

### Dávkový kontext a extraktory

- `Ctx(req, extra_li?, resp_headers?)`: sdílený výkonnostní kontext jednoho HTTP dávkového požadavku
- `Ctx::extract(key, loader)`: podle typizovaného klíče `ExtKey[T]` provede `loader` v rámci téže dávky pouze jednou a uloží výsledek nebo chybu do mezipaměti
- `ExtKey()`: přidělí globálně unikátní typizovaný klíč dávkového extraktoru
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: čtení zákl. hlaviček požadavku, domény, vyřešené IP klienta, atributů požadavku a proměnných prostředí
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: čten
- `Ctx::resp_headers()`: získá sadu hlaviček odpovědi, které budou odeslány po uvolnění bariéry zápisu
- `ClientIp` / `extract_client_ip(ctx)`: extrahuje IP adresu klienta získanou pomocí `@mw.RealIp` nebo z adresy protější strany, `to_string()` ji převede na řetězec
- `SetHeader(ctx)`: poskytuje `set(name, value)` a `append(name, value)` pro zápis hlaviček odpovědi
- `SetCookie(ctx)`: poskytuje `set(attr)`, `set_max(name, value, domain?)` a `del(name, domain?)` pro zápis `Set-Cookie`

### Rámce odpovědi a streamované odesílání

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: odešle rámec stavu úspěchu a návratovou hodnotu kódovanou pomocí `icode`
- `FrameTx::send_err(err)`: odešle rámec aplikační chyby a chybovou hodnotu kódovanou pomocí `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: odešle rámec zadaného stavu protokolu a automaticky uvolní bariéru zápisu
- `FrameTx::release_head()` / `FrameTx::is_closed()`: ručně uvolní bariéru zápisu nebo zjistí, zda se klient již odpojil
- `StreamTx(tx)`: streamovací odesílač na straně serveru, který obaluje `FrameTx` a poskytuje `send(item)`, `send_raw(payload)` a `is_closed()`
- `StatusError`: stavová výjimka vyvolaná extraktorem nebo pomocnou logikou, obsahuje `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` a `message()`
