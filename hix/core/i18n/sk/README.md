# hix/core

`hix` – jadrový časový spúšťací rámec RPC servera, zodpovedný za dekódovanie hromadných požiadaviek, konkurenčné plánovanie podvolaní a postupné zapisovanie rámčekov odpovedí v poradí ich dokončenia.

Prostredníctvom bariéry zápisu hlavičiek odpovede koordinuje zápis `Set-Cookie` a hlavičiek odpovede; pomocou vyrovnávacej pamäte kontextu hromadného spracovania opätovne využíva výsledky asynchrónneho extrahovania identity, overovacích kódov a podobných údajov v rámci rovnakého dávkového balíka; pri odpojení klienta alebo prekročení časového limitu automaticky ruší nedokončené úlohy.

Definíciu komunikačného protokolu v prevádzke pozrite v [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), základ HTTP služby v [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Príklad použitia

Importujte v `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Implementujte `RpcHandler` a pripojte ho ako HTTP službu:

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
      // Viaceré volania v rámci rovnakého dávkového balíka zdieľajú rovnaký výsledok extraktora
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Po vyhlásení writes_head možno bezpečne zapisovať do hlavičiek odpovede a Cookie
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

// Pripojte k smerovaču a nakonfigurujte parametre hromadného spracovania
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Popis rozhrania

### Plánovanie a konfigurácia služby

- `RpcHandler`: charakteristika distribúcie koncových bodov servera, zahŕňa `func_meta(func_id)` a asynchrónne `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: statické metadáta plánovania funkcie, obsahujúce polia `is_stream`, `writes_head` a `name`; predvolenú hodnotu možno vytvoriť pomocou `FuncMeta::default()`
- `RpcConfig`: konfigurácia limitov hromadného spracovania a časových limitov, zahŕňa `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` a `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: vypočíta hornú hranicu počtu bajtov tela požiadavky vrátane nákladov na metadáta
- `RpcService(handler, cfg?)`: zabalí `RpcHandler` do `@srv.Service`, prijíma hromadné požiadavky typu `PUT` a postupne vracia rámčeky
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: predvolený časový limit čakania na bariéru zápisu hlavičiek odpovede v milisekundách

### Kontext hromadného spracovania a extraktory

- `Ctx(req, extra_li?, resp_headers?)`: kontext vykonávania zdieľaný jednou hromadnou HTTP požiadavkou
- `Ctx::extract(key, loader)`: podľa typizovaného kľúča `ExtKey[T]` spustí `loader` iba raz v rámci rovnakého dávkového balíka a uloží výsledok alebo chybu do vyrovnávacej pamäte
- `ExtKey()`: prideli globálne jedinečný kľúč typu extraktora hromadného spracovania
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: načítajú základné hlavičky požiadavky, doménu, analyzovanú IP adresu klienta, atribúty požiadavky a environmentálne premenné
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: načítajú podľa typu v bajtoch rozšírené dáta hromadného spracovania alebo odpoveď na overovací kód
- `Ctx::resp_headers()`: získajú množinu hlavičiek odpovede, ktoré budú odoslané po uvoľnení bariéry zápisu
- `ClientIp` / `extract_client_ip(ctx)`: extrahujú IP adresu klienta po spracovaní pomocou `@mw.RealIp` alebo analýze adresy protistrany; `to_string()` ju prevedie na reťazec
- `SetHeader(ctx)`: poskytujú `set(name, value)` a `append(name, value)` na zápis do hlavičiek odpovede
- `SetCookie(ctx)`: poskytujú `set(attr)`, `set_max(name, value, domain?)` a `del(name, domain?)` na zápis `Set-Cookie`

### Rámčeky odpovede a postupné odosielanie

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: odošlú rámček úspešného stavu a návratovú hodnotu kódovanú pomocou `icode`
- `FrameTx::send_err(err)`: odošlú rámček aplikačnej chyby a chybovú hodnotu kódovanú pomocou `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: odošlú rámček protokolu s určeným stavom a automaticky uvoľnia bariéru zápisu
- `FrameTx::release_head()` / `FrameTx::is_closed()`: ručne uvoľnia bariéru zápisu alebo zistia, či sa klient už odpojil
- `StreamTx(tx)`: zabalí `FrameTx` do serverového odosielateľa pracujúceho s prúdom a poskytuje `send(item)`, `send_raw(payload)` a `is_closed()`
- `StatusError`: výnimka stavu vyvolaná extraktorom alebo pomocnou logikou, obsahuje `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` a `message()`
