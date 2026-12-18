# peer

ပင်လိုင်းများစွာအကြား အပြန်အလှန်ဆက်သွယ်မှုများအတွက် ယေဘုယျအသုံးပြုနိုင်သော အမြင့်ဆုံးအသုံးပြုနိုင်စွမ်းရှိသည့် ဆက်သွယ်မှုစီမံခန့်ခွဲရေး လိုင်ဘရာရီတစ်ခုဖြစ်ပြီး၊ လုပ်ငန်းအလေးချိန်ခွဲဝေမှု မူဝါဒရွေးချယ်ခြင်း၊ ထပ်ဆတိုးပြီး ပြန်လည်ကြိုးစားခြင်းနှင့် အေးခဲပိတ်ကပ်ခြင်း၊ တစ်ဦးချင်း ပြန်လည်ချိတ်ဆက်မှု ပေါင်းစပ်ခြင်း၊ အပြန်အလှန် ချိတ်ဆက်မှုတည်ဆောက်ခြင်းနှင့် ပါဝါတစ်ခုတည်းဖြင့် လုံခြုံစွာ အပျက်အစီးပြောင်းလဲခြင်းတို့ကို ပံ့ပိုးပေးသည်။

PostgreSQL၊ Valkey သို့မဟုတ် အခြားအခြေအနေမဲ့ ဆာဗာနိုဒ်များစွာရှိသည့် ဝန်ဆောင်မှုများတွင် အသုံးဝင်ပြီး၊ ဆက်သွယ်မှုစီမံခန့်ခွဲမှုနှင့် ဖတ်ရေး-ရေးသားရေး လုံခြုံရေးမူဝါဒများကို ခွဲထုတ်ထားသည်။ ခေါ်ဆိုသူက လုပ်ဆောင်မှုသည် ပါဝါတစ်ခုတည်းဖြစ်ကြောင်း `retry=true` ဖြင့် ရှင်းလင်းဖော်

## အသုံးပြုမှုဥပမာများ

`moon.pkg` တွင် import လုပ်ပါ-

```moonbit
import {
  "anydb/api/peer",
}
```

peer အများအပြားပါဝင်သည့် စာရင်း၊ smooth weighted round-robin မူဝါဒနှင့် staggered hedging delay ကို ပြင်ဆင်သတ်မှတ်ပါ-

```moonbit
// peer စာသားကြောင်းကို ခွဲခြမ်းစိတ်ဖြာပါ (port ကို တိကျစွာမသတ်မှတ်ထားပါက default_port ကို အသုံးပြုပါ)
let p1 = @peer.Peer::parse("10.0.0.1:6379", default_port=6379, weight=2)
let p2 = @peer.Peer::parse("10.0.0.2", default_port=6379, weight=1)

let conf = @peer.PeerConfig(
  [p1, p2],
  balance=@peer.Balance::RoundRobin,
  hedge_ms=50,
)
let mgr = @peer.PeerManager::connect(
  conf,
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  peer => open_backend(peer),
)
defer mgr.close()

// retry=true ကို read-only သို့မဟုတ် idempotent operation များအတွက်သာ ဖွင့်ပြီး ချိတ်ဆက်မှုပြတ်တောက်ပြီးနောက် နောက်တစ်ခုသော peer သို့ပြောင်း၍ ပြန်လည်ကြိုးစားခွင့်ပြုပါ
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## အယ်လဂိုရီသမ်များနှင့်စွမ်းဆောင်ရည်

- ဝန်ခွဲဝေခြင်း- `Order` သည် weight များညီမျှပြီး cooldown အခြေအနေတွင်ရှိသော node မရှိသည့်အခါ sorting ကို ကျော်သွားနိုင်သည့် fast path ကို ပံ့ပိုးသည်; `RoundRobin` သည် smooth weighted round-robin နှင့် node တစ်ခုတည်းအတွက် constant-time fast path ကို အကောင်အထည်ဖော်ပြီး priority အဆင့်အလိုက် weight မြင့်သော traffic ကို ညီညာစွာခွဲဝေသည်; `Random` သည် သုညမဟုတ်သော weight များကို အခြေခံ၍ cumulative sampling ပြုလုပ်သည်
- Exponential backoff cooldown- ဆက်တိုက်ပျက်ကွက်နေသော peer များကို နှစ်ဆတိုးလာသော cooldown ကြာချိန်ဖြင့် ရှောင်ရှားပြီး အမြင့်ဆုံးတန်ဖိုးကို `max_cooldown_ms` ဖြင့် ကန့်သတ်ထားသည်၊ ပြန်ချိတ်ဆက်မှုအောင်မြင်ပြီးနောက် cooldown အကြိမ်ရေကို reset လုပ်သည်
- Staggered hedging ဖြင့် ချိတ်ဆက်မှုတည်ဆောက်ခြင်း- `hedge_ms` သည် အပေါင်းတန်ဖိုးဖြစ်သည့်အခါ အဓိက dial လုပ်မှုသည် hedging ကန့်သတ်ချက်ထက် ကျော်လွန်သွားပေမယ့် ချိတ်ဆက်မှုမတည်ဆောက်နိုင်သေးပါက backup node များကို ကြိုတင်စတင်၍ ချိတ်ဆက်မှုတည်ဆောက်ရန် ယှဉ်ပြိုင်စေသည်၊ ပထမဆုံးအောင်မြင်သည့်ဘက်က ချိတ်ဆက်မှုကို လွှဲယူပြီး နှေးကွေးနေသော branch ကို ပယ်ဖျက်သည်
- Concurrent singleflight ပြန်ချိတ်ဆက်ခြင်း- [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) ကို ပြန်လည်အသုံးပြုပြီး coroutine အများအပြားက ချိတ်ဆက်မှုပြတ်တောက်ပြီးနောက် ပြန်ချိတ်ဆက်ရန် တစ်ပြိုင်နက်တည်း လှုံ့ဆော်သည့်အခါ ချိတ်ဆက်မှုတည်ဆောက်ခြင်း တစ်ကြိမ်တည်းသို့ အလိုအလျောက်ပေါင်းစပ်သည်

## Interface ရှင်းလင်းချက်

### Node ခွဲခြမ်းစိတ်ဖြာခြင်းနှင့် ရွေးချယ်မှုမူဝါဒများ

- `Peer(host, port, weight?, priority?)`、`Peer::parse(raw, default_port~, weight?, priority?)`、`Peer::parse_many(raws, default_port~, weight?, priority?)`- peer node များကို သတ်မှတ်ရန်နှင့် အစုလိုက်ခွဲခြမ်းစိတ်ဖြာရန် အသုံးပြုပြီး IPv4၊ domain name များနှင့် `[IPv6]:port` ပုံစံကို ပံ့ပိုးသည်
- `Balance`：`Order`、`Random`、`RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`：`select()`、`at(idx)` / `get(idx)`、`length()`、`mark_fail(idx)`、`mark_ok(idx)`

### Hedging ဖြင့် ချိတ်ဆက်မှုတည်ဆောက်ခြင်းနှင့် Connection Manager

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`- peer အစုအဝေးနှင့် backoff၊ hedging ပြင်ဆင်ချက်များ
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`- `PeerSet` ၏ ရွေးချယ်မှုအစဉ်အလိုက် sequential သို့မဟုတ် hedged concurrent dial လုပ်မှုကို စတင်သည်
- `PeerManager[C]`：`connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`、`acquire()`、`run_with_retry(retry~, is_transport_err, f)`、`reconnect()`、`active_peer()`、`is_closed()`、`close()`
- `PeerError`：`InvalidPeerConfig(String)`、`NoAvailablePeer(String)`、`PeerClosed`，`message()` method ကို ပံ့ပိုးပေးသည်

## Local container စမ်းသပ်ခြင်း

directory အတွင်းရှိ container ပြင်ဆင်ချက်များကို အသုံးပြု၍ node များ ရပ်နားသွားမှုနှင့် real-time switching ကို simulate လုပ်နိုင်ပါသည်၊ အသေးစိတ်ကို [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml) တွင် ကြည့်ပါ။
