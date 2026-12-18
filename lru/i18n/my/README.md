# lru

MoonBit ဖြင့်သာ ရေးသားထားသည့် စွမ်းဆောင်ရည်မြင့် generic LRU cache library တစ်ခုဖြစ်ပြီး Native နှင့် Wasm-GC target နှစ်ခုလုံးကို ထောက်ပံ့ပေးသည်။

Static index array ကို doubly linked list ၏ index များနှင့် လွတ်နေသော slot များ ပြန်လည်အသုံးပြုရန် linked list တို့နှင့် ပေါင်းစပ်၍ ဒီဇိုင်းဆွဲထားသည်။ Warmup ပြီးသည့်နောက် read/write နှင့် eviction လုပ်ငန်းများသည် amortized constant time အတွင်း ပြီးစီးပြီး node object များကိုလည်း မကြာခဏ allocate လုပ်ရမှု မရှိပါ။ Entry များကို eviction လုပ်ခြင်း၊ ဖျက်ခြင်း သို့မဟုတ် capacity လျှော့ချခြင်း ပြုလုပ်သည့်အခါ key/value reference များကို အလိုအလျောက် ရှင်းလင်းပေးသဖြင့် GC က အချိန်မီ reclaim လုပ်နိုင်သည်။

## အသုံးပြုမှု နမူနာများ

`moon.pkg` တွင် အောက်ပါအတိုင်း ထည့်သွင်းပါ:

```moonbit
import {
  "anydb/api/lru",
}
```

အရွယ်အစားသတ်မှတ်ထားသော cache ကို ဖန်တီးခြင်း၊ ရှာဖွေမှု hit ဖြစ်ပါက နောက်ဆုံးအသုံးပြုအစဉ်သို့ ရွှေ့ပြောင်းခြင်းနှင့် eviction slot ကို တိုက်ရိုက်ကြိုတင်သတ်မှတ်ခြင်း:

```moonbit
// အများဆုံး entry အရေအတွက်သတ်မှတ်ထားသော cache ကို ဖန်တီးပြီး key-value အတွဲများကို ရေးသွင်းပါ
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// ဖတ်ရှုမှု hit ဖြစ်ပါက ၎င်းကို နောက်ဆုံးအသုံးပြုထားသည့် အစွန်းသို့ ရွှေ့ပြောင်းပေးပြီး peek ကမူ မူလအစဉ်ကို ထိန်းသိမ်းထားသည်
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Entry အသစ် မရေးသွင်းမီ အကြာဆုံးမသုံးစွဲတော့သော entry ကို ကြိုတင် eviction လုပ်နိုင်သဖြင့် ပြင်ပရှင်းလင်းရေးကုန်ကျစရိတ်များနှင့် ပေါင်းစပ်နိုင်သည်
let pre_evict = cache.evict_if_full()
```

## ဒီဇိုင်းနှင့် စွမ်းဆောင်ရည်

- အောက်ခံတွင် heap pointer များအစား integer index များဖြင့် doubly linked list ကို ထိန်းသိမ်းထားသဖြင့် GC scan ဖိအားကို လျှော့ချပြီး cache locality ကို မြှင့်တင်ပေးသည်
- လွတ်နေသော slot များ၏ linked list နှင့် `Map[K, Int]` index ကို ပူးပေါင်းအသုံးပြုထားသဖြင့် `get`၊ `put` နှင့် `remove` တို့အားလုံးသည် constant time complexity ရှိသည်
- `evict_if_full()` နှင့် `pop_lru()` တို့ကို ပံ့ပိုးပေးထားသဖြင့် အထက်လွှာများ (ဥပမာ PostgreSQL prepared statement cache) သည် eviction ဖြစ်ပွားသည့်အခါ statement ပိတ်ခြင်း message များကို network round-trip တစ်ကြိမ်တည်းအတွင်း ပေါင်းစပ်ပေးပို့နိုင်သည်
- Runtime တွင် capacity ကို dynamic ပြင်ဆင်ခြင်း (`resize`) နှင့် capacity သုညဖြင့် cache လုပ်ဆောင်ချက်ကို ပိတ်ထားသည့် mode တို့ကို ထောက်ပံ့သည်

## API ရှင်းလင်းချက်

### ဖန်တီးခြင်းနှင့် Capacity စစ်ဆေးခြင်း

- `Lru(capacity)`: အများဆုံး entry အရေအတွက်အလိုက် cache ကို ဖန်တီးပြီး capacity သည် သုည သို့မဟုတ် အနုတ်ကိန်းဖြစ်ပါက cache လုပ်ဆောင်ချက်ကို အလိုအလျောက် ပိတ်ထားသည်
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: Capacity ကို စစ်ဆေးခြင်း သို့မဟုတ် dynamic လျှော့ချခြင်း ပြုလုပ်နိုင်ပြီး အများဆုံးကန့်သတ်ချက်ထက် ကျော်လွန်ပါက eviction ခံရသော entry စာရင်းကို LRU အစဉ်အတိုင်း ပြန်ပေးသည်

### ဖတ်ရှုခြင်း၊ ရေးသားခြင်းနှင့် Eviction လုပ်ငန်းများ

- `get(key)` / `peek(key)` / `contains(key)`: Entry များကို ရှာဖွေသည်။ `get` ကသာ နောက်ဆုံးအသုံးပြုမှုအစဉ်ကို update လုပ်သည်
- `peek_mru()` / `peek_lru()`: အစဉ်ကို မပြောင်းလဲဘဲ အရှေ့ဆုံးနှင့် အနောက်ဆုံး entry များကို ကြည့်ရှုသည်
- `iter()`: နောက်ဆုံးအသုံးပြုထားသည့် entry မှ အကြာဆုံးမသုံးစွဲတော့သော entry အထိ အစဉ်အတိုင်း key-value အတွဲများကို ဆင့်ကာကြည့်ရှုသည်
- `put(key, val)` / `get_or_insert(key, init)`: တန်ဖိုးရေးသွင်းခြင်း သို့မဟုတ် လိုအပ်သည့်အခါမှ စတင်ဖန်တီးခြင်း ပြုလုပ်နိုင်ပြီး cache ပြည့်နေပါက eviction ခံရသော key-value အတွဲဟောင်းကို ပြန်ပေးသည်
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: တိကျစွာ eviction လုပ်ခြင်း၊ entry တစ်ခုချင်းစီကို ဖျက်ခြင်း သို့မဟုတ် အတွင်းပိုင်း storage ကို reset လုပ်ခြင်း

ရင်းမြစ် code နှင့် test များကို [lru](https://atomgit.com/anydb/api/tree/main/lru) တွင် ကြည့်ရှုနိုင်သည်။
