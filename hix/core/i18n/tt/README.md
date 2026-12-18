# hix/core

`hix` — сервер як RPC төп ретингы, пакетлы соравларны декодлар, алым чакыруларны конкурент диспетчерлый һәм җавап фреймнарны тәмамлану тәртибендә агымлы яза.

Җавап башы язылу бәррерсе аша `Set-Cookie` һәм җавап башлары язуны координатлый, пакет контекст кэш аша бер үк пакет эчендәге идентификация, тикшерү коды кебек асинхрон экстракция нәтиҗәләрен кабат куллана, клиент тоташышсыз булганда яки вакыт чыкканда тәмамланмаган эшләрне автоматик ертә.

Онлайн коммуникация протокол тәэрифләмәсен [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) буенча, HTTP хезмәт нигезен [http/srv](https://github.com/anydb-run/api/tree/main/http/srv) буенча карарга мөмкин.

## Кулланыу мисаллары

`moon.pkg` эченә кертү:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

`RpcHandler` не амалга ашырып HTTP хезмәте итеп ияләштерү:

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
      // Бер үк пакет эчендә берничә чакыру бер үк экстрактор нәтиҗәсен уртаклаштыра
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // writes_head игълан ителгәннән соң җавап башларына һәм Cookie-ларга имин язу мөмкин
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

// Маршрутизаторга ияләштереп пакетлы эшкәртү параметрларын көйләү
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Интерфейс аңлатылмасы

### Хезмәт диспетчерлауы һәм көйләү

- `RpcHandler`: сервер як чиге диспетчерлау үзенчәлеге, `func_meta(func_id)` һәм асинхрон `call(ctx, func_id, call_id, arg, tx)` үзәкләре
- `FuncMeta`: функция статик диспетчерлау метасы, `is_stream`, `writes_head` һәм `name` кырлары бар, `FuncMeta::default()` аша заманбелән кыйммәт төзеп була
- `RpcConfig`: пакет чикләре һәм вакыт чикләре көйләү, `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` һәм `head_barrier_timeout_ms` үзәкләре
- `RpcConfig::max_raw_len()`: мета мәгълүмат өстәмәсе дә исәпкә алынганда сорав бәде байт чиге
- `RpcService(handler, cfg?)`: `RpcHandler` не `@srv.Service` итеп җыя, `PUT` пакетлы соравлар кабул итә һәм фреймнарны агымлы кире кайтара
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: җавап башы язылу бәррерсенең заманбелән көтү вакыт чиге (мс)

### Пакет контексты һәм экстракторлар

- `Ctx(req, extra_li?, resp_headers?)`: бер HTTP пакетлы сорав өчен уртак үтәлеш контексты
- `Ctx::extract(key, loader)`: тәэрифләнгән ачкыч `ExtKey[T]` буенча бер үк пакет эчендә `loader` не бары тик бер тапкыр гына үтәргә һәм нәтиҗәне яки хатаны кәштә ясарга
- `ExtKey()`: глобаль беркетеп пакет экстракторы тип ачкычы бүләр
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: асылгы сорав башлары, домен, эшкәртеп чыгарылган клиент IP, сорав атрибутлары һәм тирә-монәт үзгәрткечләрен укый
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: тип байтлар буенча пакет киңәйтмә йөген яки капча-код җавабын укый
- `Ctx::resp_headers()`: бәррерсе ачылган соң җибәреләчәк җавап башлары җыелмасын ала
- `ClientIp` / `extract_client_ip(ctx)`: `@mw.RealIp` яки каршы як адресы аша эшкәртеп чыгарылган клиент IP ны экстракция, `to_string()` аша тәрәккә әйләндерә
- `SetHeader(ctx)`: `set(name, value)` һәм `append(name, value)` аша җавап башлары язарга мөмкинлек бирә
- `SetCookie(ctx)`: `set(attr)`, `set_max(name, value, domain?)` һәм `del(name, domain?)` аша `Set-Cookie` язарга мөмкинлек бирә

### Җавап фреймнары һәм агымлы җибәрү

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: уңышлы халәт фреймын һәм `icode` кодлашкан кайту кыйммәтен җибәрә
- `FrameTx::send_err(err)`: бизнес хата фреймын һәм `icode` кодлашкан хата кыйммәтен җибәрә
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: билгеләнгән протокол халәт фреймын җибәрә һәм язылу бәррерсен автоимәтән ача
- `FrameTx::release_head()` / `FrameTx::is_closed()`: язылу бәррерсен кул белән ачарга яки клиент тоташышсыз булуын тикшерергә
- `StreamTx(tx)`: `FrameTx` ны сервер як агымлы җибәрүче итеп җыя, `send(item)`, `send_raw(payload)` һәм `is_closed()` тәэмин итә
- `StatusError`: экстрактор яки ярдәмче логика тапкан халәт тәэсере, `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` һәм `message()` үзәкләре
