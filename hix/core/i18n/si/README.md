# hix/core

`hix` සේවාපැත්ත RPC ප්‍රධාන ක්‍රියාකාරී පරිසරය; සමූහ ඉල්ලීම් විසංකේතනය කිරීම, උප-ඇමතුම් සමකාලීනව ක්‍රමගත කිරීම සහ සම්පූර්ණ වූ අනුපිළිවෙළට ප්‍රතිචාර රාමු ප්‍රවාහාත්මකව ආපසු ලිවීම සඳහා වගකීවේ.

ප්‍රතිචාර හෙඩර් ලිවීමේ බැරියරය මඟින් `Set-Cookie` සහ ප්‍රතිචාර හෙඩර් ලිවීම සම්බන්ධීකරණය කරයි; සමූහ සන්දර්භ කැෂ් මඟින් එකම සමූහය තුළ අනන්‍යතා, සත්‍යාපන කේත වැනි අසමකාලීනව ව්‍යුත්පන්න කළ ප්‍රතිඵල නැවත භාවිතා කරයි; පාරිභෝගික සම්බන්ධතාව කඩවීම හෝ කාලසීමාව ඉක්මවීම සිදුවූ විට අසම්පූර්ණ කාර්යයන් ස්වයංක්‍රීයව අවලංගු කරයි.

ඔන්ලයින් සන්නිවේදන ප්‍රොටෝකෝලයේ අර්ථ දැක්වීම [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) හි දැක්වේ; HTTP සේවා පදනම [http/srv](https://github.com/anydb-run/api/tree/main/http/srv) හි දැක්වේ.

## භාවිත නිදර්ශනය

`moon.pkg` තුළ ආයාත් කරන්න:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

`RpcHandler` ක්‍රියාත්මක කර HTTP සේවාවක් ලෙස සවි කරන්න:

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
      // එකම සමූහය තුළ වාර ගණනක් කළ ඇමතුම් එකම ව්‍යුත්පාදක ප්‍රතිඵලය බෙදාගනී
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // writes_head ප්‍රකාශයෙන් පසු ප්‍රතිචාර හෙඩර් සහ Cookie ආරක්ෂිතව ලිවිය හැක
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

// රවුටරයට සවි කර සමූහකරණ පරාමිති සකසන්න
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## අතුරුමුහුණත් විස්තර

### සේවා ක්‍රමගත කිරීම සහ සැකසුම්

- `RpcHandler`: සේවාපැත්ත අන්තයේ ව්‍යාප්ති ලක්ෂණයක්; `func_meta(func_id)` සහ අසමකාලීන `call(ctx, func_id, call_id, arg, tx)` ඇතුළත් වේ
- `FuncMeta`: ශ්‍රිතයේ ස්ථිර ක්‍රමගත කිරීමේ මෙටාදතා; `is_stream`, `writes_head` සහ `name` ක්ෂේත්‍ර ඇතුළත් වේ; `FuncMeta::default()` මඟින් පෙරනිමි අගයන් ගොඩනඟාගත හැක
- `RpcConfig`: සමූහ සීමා සහ කාලසීමා සැකසුම්; `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` සහ `head_barrier_timeout_ms` ඇතුළත් වේ
- `RpcConfig::max_raw_len()`: මෙටාදතා වියදම ඇතුළුව ඉල්ලීම් ශරීරයේ බයිට් උපරිමය ගණනය කරයි
- `RpcService(handler, cfg?)`: `RpcHandler` එක `@srv.Service` ලෙස වැස්ට කරයි; `PUT` සමූහ ඉල්ලීම් පිළිගෙන ප්‍රතිචාර රාමු ප්‍රවාහාත්මකව ආපසු ලබා දෙයි
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: ප්‍රතිචාර හෙඩර් ලිවීමේ බැරියරය සඳහා පෙරනිමි බලා සිටීමේ කාලසීමා මිලිතත්පර

### සමූහ සන්දර්භ සහ ව්‍යුත්පාදක

- `Ctx(req, extra_li?, resp_headers?)`: එක් HTTP සමූහ ඉල්ලීමකට පොදු වූ ක්‍රියාකාරී සන්දර්භය
- `Ctx::extract(key, loader)`: වර්ගීකෘත `ExtKey[T]` යතුර මඟින් එකම සමූහය තුළ `loader` එක එක් වරක් පමණක් ක්‍රියාත්මක කර ප්‍රතිඵලය හෝ දෝෂය කැෂ් කරයි
- `ExtKey()`: ගෝලීයව අනන්‍ය සමූහ ව්‍යුත්පාදක වර්ග යතුරක් වෙන් කරයි
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: යටිතල ඉල්ලීම් හෙඩර්, ඩොමේන් නාමය, විශ්ලේෂණය කළ පාරිභෝගික IP, ඉල්ලීම් ගුණාංග සහ පරිසර විචල්‍ය කියවයි
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: වර්ග බයිට් අනුව සමූහ විස්තාරණ ප්‍රයෝජන දත්ත හෝ කැප්චා පිළිතුර කියවයි
- `Ctx::resp_headers()`: ලිවීමේ බැරියරය මුදාහැරීමෙන් පසු යවනු ලබන ප්‍රතිචාර හෙඩර් සමූහය ලබා ගනී
- `ClientIp` / `extract_client_ip(ctx)`: `@mw.RealIp` හෝ ප්‍රතිපාර්ශ්වික ලිපිනය විශ්ලේෂණය කිරීමෙන් පාරිභෝගික IP ව්‍යුත්පන්න කරයි; `to_string()` මඟින් පෙළක් බවට පරිවර්තනය කරයි
- `SetHeader(ctx)`: ප්‍රතිචාර හෙඩර් ලිවීමට `set(name, value)` සහ `append(name, value)` සපයයි
- `SetCookie(ctx)`: `Set-Cookie` ලිවීමට `set(attr)`, `set_max(name, value, domain?)` සහ `del(name, domain?)` සපයයි

### ප්‍රතිචාර රාමු සහ ප්‍රවාහාත්මක යැවීම

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: සාර්ථකත්ව තත්ත්ව රාමුවක් සහ `icode` මඟින් කේතගත කළ ආපසු අගය යවයි
- `FrameTx::send_err(err)`: ව්‍යාපාරික දෝෂ රාමුවක් සහ `icode` මඟින් කේතගත කළ දෝෂ අගයක් යවයි
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: නිශ්චිත ප්‍රොටෝකෝල තත්ත්ව රාමුවක් යවන අතර ලිවීමේ බැරියරය ස්වයංක්‍රීයව මුදාහරියි
- `FrameTx::release_head()` / `FrameTx::is_closed()`: ලිවීමේ බැරියරය අතින් මුදාහරියි හෝ පාරිභෝගිකයා සම්බන්ධතාව කඩ කර ඇත්දැයි පරීක්ෂා කරයි
- `StreamTx(tx)`: `FrameTx` වැස්ට කරන සේවාපැත්ත ප්‍රවාහාත්මක යවන්නෙකු; `send(item)`, `send_raw(payload)` සහ `is_closed()` සපයයි
- `StatusError`: ව්‍යුත්පාදකයක් හෝ සහායක තර්කයක් විසින් විසි කරනු ලබන තත්ත්ව අපවාදයක්; `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` සහ `message()` ඇතුළත් වේ
