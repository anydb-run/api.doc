# conn

PostgreSQL နှင့် Valkey ကြား ဝေမျှသော အောက်ခံ connection engine ဖြစ်ပြီး၊ full-duplex micro-batch coalescing Leader-Follower pipeline၊ key-based single-flight connection cache pool နှင့် bounded semaphore connection pool တို့ကို ပံ့ပိုးပေးသည်။

Full-duplex socket read/write၊ async write coalescing၊ `@rt.pause()` batch flush၊ Leader-Follower response decode/dispatch၊ concurrent cancel skip နှင့် exclusive transaction gate တို့ကို တစ် package တည်းတွင် စုစည်းထားသဖြင့် upper-layer protocol client များသည် frame parsing နှင့် semantic layer အပေါ်သာ အာရုံစိုက်နိုင်သည်။ အောက်ခံ sliding stream read buffer `ReadBuf` ကို [buf](https://github.com/anydb-run/api/tree/main/buf) တွင် တည်ရှိသည်။

## အသုံးပြုပုံနမူနာ

`moon.pkg` တွင် အောက်ပါအတိုင်း import ပါ။

```moonbit
import {
  "anydb/api/conn",
}
```

Transport layer နှင့် protocol codec adapter တို့အပေါ် အခြေခံ၍ ယေဘုယျ full-duplex pipeline တစ်ခု တည်ဆောက်ပြီး၊ connection pool အတွင်း node address အလိုက် connection များကို ပြန်လည်အသုံးပြုပါ။

```moonbit
// Codec ဖြင့် request/response frame stream protocol များကို adapt လုပ်ပါ
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Full-duplex တစ်ပြိုင်နက်လုပ်ဆောင်မှု၊ အတွင်းပိုင်းတွင် အနီးကပ်တောင်းဆိုမှုများကို အလိုအလျောက် micro-batch ပေါင်းစည်း၍ ရေးသွင်းခြင်း
let reply = pipe.execute(wire_bytes, req)

// Address အလိုက် connection cache ထားပြီး၊ concurrent first-connection များကို auto single-flight coalesce လုပ်သည်
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Design နှင့် Performance

- Micro-batch write coalescing—write mutex gate အောက်တွင် ပို့ဆောင်မည့် frame များကို ယာယီ cache ထားပြီး `@rt.pause()` ဖြင့် လက်ရှိ micro-task scheduling slice ကို လွှတ်ပေးသည်။ ထို့နောက် တစ် round တည်းရှိ concurrent coroutine များမှ submit လုပ်ထားသော message များကို single write အဖြစ် ပေါင်းစည်းသည်။ Upper limit ကို `WRITE_COALESCE_LIMIT` ဖြင့် ထိန်းချုပ်ထားပြီး system call နှင့် edge runtime interaction round-trip များကို လျှော့ချပေးသည်။
- Leader-Follower read convergence—တစ်ချိန်တည်းတွင် leader coroutine တစ်ခုတည်းသာ transport stream ကို ဖတ်ရှုပြီး၊ queue head request သို့ အစဉ်တစ်ပြေးညီ deliver ခြင်း သို့မဟုတ် cancelled request များကို skip ခြင်းတို့ကို လုပ်ဆောင်သည်။ Complete သို့မဟုတ် exit မတိုင်မီ next waiter ကို wake up ပေးသဖြင့် reader concurrent contention နှင့် pipeline misalignment များကို ရှောင်ရှားနိုင်သည်။
- Transaction exclusive gate—`with_exclusive` သည် transaction သို့မဟုတ် batch operation ပြီးစီးမတိုင်မီ နောက်ဆက်တွဲ ordinary concurrent request များကို block ခဲ့ထားသဖြင့် အခြား coroutine များ၏ write များ transaction stream အတွင်း ရောဝင်မှုကို တားဆီးပေးသည်။

## Interface Documentation

### Protocol Adapter နှင့် Full-Duplex Pipeline

- `Codec[Req, Resp]` နှင့် `StepResult[Resp]`—`feed`၊ `step` နှင့် `on_fatal` များဖြင့် chunked binary input နှင့် request completion တို့ကို decouple လုပ်ထားသည်။ `StepResult` တွင် `NeedMore`၊ `Done(Resp)` နှင့် `Failed(Error)` တို့ ပါဝင်သည်။
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`—full-duplex connection pipeline တစ်ခုကို ဖန်တီးသည်။
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`—byte slice ကို submit လုပ်ခြင်း သို့မဟုတ် shared `@buf.ByteBuf` တွင် တိုက်ရိုက် write လုပ်ပြီး response ကို စောင့်ဆိုင်းသည်။
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`—exclusive transaction gate၊ single-step pump ဖြင့် frame push လုပ်ခြင်းနှင့် write queue idle ဖြစ်သည်အထိ စောင့်ဆိုင်းခြင်းတို့ကို လုပ်ဆောင်သည်။
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`—pipeline status query နှင့် failure convergence တို့ကို လုပ်ဆောင်သည်။

### Connection Pool နှင့် Error Classification

- `Pool(is_closed~, close_conn~, closed_error~)`—key-based single-flight reuse connection pool ဖြစ်ပြီး `acquire(key, open)`၊ `get_if_live(key)`၊ `invalidate(key)`၊ `close_all()`၊ `is_closed()` နှင့် `length()` တို့ကို ပံ့ပိုးသည်။
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`—semaphore အပေါ်အခြေခံသော bounded borrow/return connection pool ဖြစ်ပြီး return health check နှင့် `with_conn(f)`၊ `idle_count()`၊ `total_count()`၊ `is_closed()` နှင့် `close()` တို့ကို ပံ့ပိုးသည်။
- `classify_error(err)` နှင့် `ErrKind`（`Closed`၊ `Timeout`၊ `Transport(String)`၊ `Other`）—အောက်ခံ error များကို unified error category များအဖြစ် ခွဲခြမ်းသည်။

Source code နှင့် test များကို [conn](https://github.com/anydb-run/api/tree/main/conn) တွင် ကြည့်ရှုနိုင်သည်။
