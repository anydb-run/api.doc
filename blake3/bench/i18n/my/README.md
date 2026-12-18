# blake3/bench

BLAKE3 ခိုင်လုံရေးဆိုင်ရာ ဟက်ရှ်နှင့် အစိတ်အပိုင်းဆိုင်ရာ သစ်တောပေါင်းစပ်မှု စွမ်းဆောင်ရည်စံနှုန်းစစ်ဆေးရေးအစုဖြစ်ပြီး၊ ပစ်မှတ်များစွာအကြား throughput ကို တိုင်းတာကာ တရားဝင် Rust `blake3` နှင့် `b3_tree` တို့နှင့် နှိုင်းယှဉ်စစ်ဆေးသည်။

အဓိက လိုင်ဘရာရီသည် [blake3](https://github.com/anydb-run/api/tree/main/blake3) တွင်ရှိပြီး၊ အလုံးစုံ စံနှုန်းစစ်ဆေးရေးကိရိယာကို [bench](https://github.com/anydb-run/api/tree/main/bench) တွင် တွေ့မြင်နိုင်သည်။

## လည်ပတ်နည်း

Native သို့မဟုတ် Wasm-GC အောက်တွင် release စံနှုန်းစစ်ဆေးမှုကို လည်ပတ်ပါ (JSON အညွှန်းကိန်းများ ထုတ်ပေးသည်)：

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Rust ထိန်းချုပ်အုပ်စုနှင့် MoonBit ပစ်မှတ်များစွာအကြား အလုံးစုံ စစ်ဆေးမှုကို လည်ပတ်ပါ：

```bash
bun ./blake3/bench/script/run.js
```

ဒေသတွင်း ကြိုတင်ကြည့်ရှုခြင်း သို့မဟုတ် နှိုင်းယှဉ် SVG ပုံကြမ်းများ ဖန်တီးခြင်း၊ ထို့ပြင် အပူချိန်မြင့်နေရာများ စမ်းသပ်တိုင်းတာခြင်းနှင့် WAT ခွဲခြမ်းစိတ်ဖြာခြင်းတို့ကို လည်ပတ်ပါ：

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## စစ်ဆေးမည့်အကြောင်းအရာများ

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`：သင့်လျော်သော အသုံးပြုမှုအရွယ်အစားများအောက်တွင် `@blake3.hash` ၏ တစ်ကြိမ်သော ဟက်ရှ်ထုတ်လုပ်မှု throughput
- `hash_blocks_4m`：`@blake3.hash_blocks` က အကြီးစား payload များပေါ်တွင် အစိတ်အပိုင်းဟက်ရှ်အားလုံးကို ထုတ်ပေးရာတွင် ကုန်ခန်းသောအချိန်
- `merge_root`：`@blake3.merge_root` က အစိတ်အပိုင်းဟက်ရှ် array များအပေါ် Merkle သစ်တောပေါင်းစပ်မှုကို ဆောင်ရွက်ရာတွင် ကုန်ခန်းသောအချိန်
