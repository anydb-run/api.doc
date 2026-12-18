# hix/core

`hix` ເປັນ runtime ຫຼັກຂອງ RPC ຝ່າຍ server, ສຳຜັນ decode ຄຳສະໜອງ batch, ຈັດການ sub-call ແບບ concurrent ແລະ ຂຽນ response frame ກັບຄືນແບບ streaming ຕາມລຳດັບການສຳເລັດ.

ຜ່ານ response header write barrier ຈັດການການຂຽນ `Set-Cookie` ແລະ response header, ໃຊ້ cache ຂອງ batch context ເພື່ອນຳໃຊ້ຜົນ extract ແບບ async ທາງ identity, captcha ໃນ batch ດຽວກັນ, ແລະ auto cancel ງານທີ່ຍັງບໍ່ສຳເລັດເມື່ອ client disconnect ຫຼື timeout.

ນິຍາມ protocol ການສື່ສານ online ເບິ່ງໄດ້ຢ່າງ [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), ພື້ນຖານ HTTP service ເບິ່ງໄດ້ຢ່າງ [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## ຕົວຢ່າງການໃຊ້

ນຳໃຊ້ໃນ `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

ສ້າງ `RpcHandler` ແລະ ຕິດຕັ້ງເປັນ HTTP service:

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
      // ການເອີ້ນຫຼາຍຄັ້ງໃນ batch ດຽວກັນຈະ share ຜົນຂອງ extractor ດຽວກັນ
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // ຫຼັງຈາກ declare writes_head ແລ້ວ ສາມາດຂຽນ response header ແລະ Cookie ໄດ້ຢ່າງປອດໄພ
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

// ຕິດຕັ້ງເຂົ້າ router ແລະ ກຳນົດ parameter ການ batch process
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## ຄຳອະທິບາຍ interface

### ການ dispatch ແລະ ກຳນົດ config ຂອງ service

- `RpcHandler`: trait ສຳລັບການ dispatch endpoint ຝ່າຍ server, ປະກອບມີ `func_meta(func_id)` ແລະ `call(ctx, func_id, call_id, arg, tx)` ແບບ async
- `FuncMeta`: metadata ສຳລັບການ dispatch function ແບບ static, ປະກອບມີ fields `is_stream`, `writes_head` ແລະ `name`, ສາມາດສ້າງ default value ໄດ້ດ້ວຍ `FuncMeta::default()`
- `RpcConfig`: ກຳນົດ limit batch ແລະ timeout, ປະກອບມີ `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` ແລະ `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: ຄຳນວນຂອບເຂດ max ຂອງ bytes ໃນ request body ທີ່ລວມ metadata overhead ດ້ວຍ
- `RpcService(handler, cfg?)`: wrap `RpcHandler` ເປັນ `@srv.Service`, ຮັບ `PUT` batch request ແລະ ຕ້ອນກັບ frame ແບບ streaming
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: default timeout (ms) ການລໍຖ້າຂອງ response header write barrier

### Batch context ແລະ extractor

- `Ctx(req, extra_li?, resp_headers?)`: execution context ທີ່ share ໃນ HTTP batch request ເທື່ອດຽວ
- `Ctx::extract(key, loader)`: ໃຊ້ typed key `ExtKey[T]` ເພື່ອ execute `loader` ພຽງເທື່ອງດຽວໃນ batch ແລ້ວ cache ຜົນ ຫຼື error
- `ExtKey()`: ສະແດງ typed key ທີ່ unique ໃນລະດັບ global ສຳລັບ batch extractor
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: ດາດ request headers ຫຼັກ, domain, client IP ທີ່ parse ແລ້ວ, request attributes ແລະ environment variables
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: ດາດ batch extension payload ຫຼື captcha answer ແບບ typed bytes
- `Ctx::resp_headers()`: ດາດ response headers ທີ່ຈະແຈ້ງຫຼັງຈາກ release ບ່ອນ write barrier
- `ClientIp` / `extract_client_ip(ctx)`: ດາດ client IP ທີ່ parse ຜ່ານ `@mw.RealIp` ຫຼື remote address, `to_string()` ປ່ຽນເປັນ string
- `SetHeader(ctx)`: ຕັ້ງ `set(name, value)` ແລະ `append(name, value)` ເພື່ອຂຽນ response header
- `SetCookie(ctx)`: ຕັ້ງ `set(attr)`, `set_max(name, value, domain?)` ແລະ `del(name, domain?)` ເພື່ອຂຽນ `Set-Cookie`

### Response frame ແລະ streaming send

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: ສົ່ງ frame ສະຖານະສຳເລັດ ແລະ return value ທີ່ encode ເປັນ `icode`
- `FrameTx::send_err(err)`: ສົ່ງ frame ຜິດບຳເຫດ ແລະ error value ທີ່ encode ເປັນ `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: ສົ່ງ protocol status frame ຕາມທີ່ກຳນົດ ແລ້ວ auto release ບ່ອນ write barrier
- `FrameTx::release_head()` / `FrameTx::is_closed()`: release ບ່ອນ write barrier ດ້ວຍມື ຫຼື ກວດວ່າ client disconnect ຫຼືບໍ່
- `StreamTx(tx)`: server streaming sender ທີ່ wrap `FrameTx`, ຕັ້ງ `send(item)`, `send_raw(payload)` ແລະ `is_closed()`
- `StatusError`: status exception ທີ່ extractor ຫຼື auxiliary logic throw, ປະກອບມີ `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` ແລະ `message()`
