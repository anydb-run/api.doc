# bench

အပိုကိစ္စများအကြား မျှဝေသုံးစွဲသော စွမ်းဆောင်ရည် မိုက်ခရိုဘင်ချ်မာက် အကူအညီ library တစ်ခုဖြစ်ပြီး၊ အလိုအလျောက်ညှိနှိုင်းသော median timing tool၊ သေချာပေါက် test data builder နှင့် JSON metric formatting tool တို့ကို ပံ့ပိုးပေးကာ Native၊ Wasm၊ Wasm-GC နှင့် JS target များကို ထောက်ပံ့သည်။

## အသုံးပြုပုံ နမူနာ

`moon.pkg` တွင် ဝင်ရောက်ခေါ်ဆိုရန်။

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

အလိုအလျောက်ညှိနှိုင်းသော median timer ဖြင့် sync နှင့် async kernel အချိန်ကုန်ခန်းမှုကို တိုင်းတာပြီး ပုံစံတစ်မျိုးတည်းဖြင့် ဖွဲ့စည်းထားသော metric များကို ထုတ်ပေးပါ။

```moonbit
// သေချာပေါက် input slice ကို ပြင်ဆင်ပြီး အလိုအလျောက်ညှိနှိုင်းသည့် micro benchmark timing ကို လုပ်ဆောင်သည်
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// byte throughput ပုံစံဖြင့် JSON metric များကို ထုတ်ပေးသည်
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Interface ရှင်းလင်းချက်

### အလိုအလျောက်ညှိနှိုင်းသော Median Timing

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`：တစ်ကြိမ်သာ warm-up သို့မဟုတ် အချိန် budget အရ iteration အရေအတွက်ကို ချိန်ညှိပြီး `(median_us, xor_sink)` ကို ပြန်ပေးသည်။
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`：async workload ၏ round တစ်ခုစီအတွက် median microsecond အချိန်ကုန်ခန်းမှုကို တိုင်းတာသည်။

### သေချာပေါက် Data နှင့် JSON Metric

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`：benchmark စမ်းသပ်မှုအသီးသီးတွင် ထပ်တလဲလဲရရှိနိုင်သော pseudo-random byte sequence များကို ဖန်တီးသည်။
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`：စံ benchmark ရလဒ် JSON object များကို တည်ဆောက်သည်။

Source code နှင့် test များကို [bench](https://atomgit.com/anydb/api/tree/main/bench) တွင် ဖတ်ရှုနိုင်သည်။
