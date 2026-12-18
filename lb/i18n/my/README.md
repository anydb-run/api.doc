# lb

MoonBit တစ်မျိုးတည်းဖြင့် အပြည့်အစုံရေးသားထားသော load balancing နှင့် exponential backoff algorithm library၊ ပြင်ပ dependency သာမိုင်း၊ Native၊ Wasm-GC၊ Wasm နှင့် JS target အားလုံးကို တစ်ပြိုင်နက် support လုပ်သည်။

Smooth weighted round-robin (SWRR)၊ equal-probability နှင့် weighted random shuffle၊ jitter ပါဝင်သော truncated exponential backoff algorithm တို့ကို ခွဲထုတ်ထားပြီး၊ system clock သို့မဟုတ် random source နှင့် မချိတ်ဆက်ထားသဖြင့် deterministic unit test နှင့် cross-platform reuse အတွက် အဆင်ပြေသည်။

## အသုံးပြု နမူနာ

`moon.pkg` ထဲတွင် ထည့်သွင်းရန်:

```moonbit
import {
  "anydb/api/lb",
}
```

Exponential backoff နှင့် smooth weighted round-robin scheduler ကို configure လုပ်ရန်:

```moonbit
// attempt ကြိမ်မြောက် reconnect delay ကို တွက်ချက်သည်၊ upper limit ဖြင့် ဖုံးအုပ်ပြီး jitter strategy ပေါင်းထည့်သည်
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// weight အရ smooth weighted round-robin scheduler ကို ဖန်တီးသည်
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// candidate node slice ၏ failover order ကို in-place တွက်ချက်သည်
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algorithm နှင့် Features

- `Swrr` သည် node အားလုံး၏ weight တူညီပါက O(1) cursor round-robin fast path ကို သွားမည်။ weight မတူညီပါက smooth distribution ကို ထိန်းသိမ်းပြီး၊ နှုန်းမြင့် node ၏ continuous burst ကို ရှောင်ကြဉ်မည်
- `Swrr::order_subset`၊ `uniform_shuffle` နှင့် `weighted_shuffle` တို့သည် index range ပေါ်အခြေခံ၍ in-place reorder ကို support လုပ်ပြီး၊ ပြင်ပ slice allocation သာမိုင်း
- `Backoff::delay_ms` သည် bit operation ဖြင့် truncated upper limit ကို ထိန်းချုပ်ပြီး `Int64` arithmetic ဖြင့် displacement overflow ကို ကာကွယ်သည်၊ `None`၊ `Full` နှင့် `Equal` jitter ကို support လုပ်သည်

## API Reference

### ပုံသေအထိတန်းတင် Exponential Backoff

- `Jitter`：တုန်ခားမှု ပုံစံ enum（`None`၊ `Full`၊ `Equal`）
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`：configuration ကို ဖန်တီးပြီး backoff milliseconds ကို တွက်ချက်သည်

### Smooth Weighted Round-Robin နှင့် Shuffle

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`：scheduler state ကို ဖန်တီးခြင်းနှင့် ပြန်လည် reset
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`：next node ကို သတ်မှတ်ခြင်း သို့မဟုတ် candidate slice ၏ priority sequence ကို စီရခြင်း
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`：without-replacement equal-weight နှင့် weighted shuffle

### Error Types

- `LbError`：`InvalidBackoff` နှင့် `InvalidWeights` ပါဝင်ပြီး `message()` method ပေးစွက်သည်

Source code နှင့် test သည် [lb](https://github.com/anydb-run/api/tree/main/lb) တွင် ကြည့်ရှုနိုင်သည်။
