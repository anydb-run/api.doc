# icode/bench

MoonBit ဆီရီးယားလိုက်မှု အခြေခံစွမ်းဆောင်ရည်စမ်းသပ်ရေးအစု၊ ဒေတာအစုတစ်ခုတည်းအောက်တွင် `icode`၊ `moonbitlang/protobuf` နှင့် စံကျမ်းသိုလှောင်း `@json` တို့၏ စွမ်းဆောင်ရည်နှင့် အရွယ်အစားကို နှိုင်းယှဉ်သည်။

## စမ်းသပ်ရေးဒေတာအစု

- `log`：ဖွဲ့စည်းပုံပါ ဝင်ရောက်မှုလော့ဂ် ၁၀,၀၀၀ ခု
- `mesh`：3D တြိဂံထောင့်မှတ် ၂၅,၀၀၀ ပါ မှန်းကွက်
- `minecraft_savedata`：နက်ရှိုင်းစွာ အလွှာခွဲထားသော ကစားသမားသိမ်းဆည်းဖိုင် ၅၀၀
- `mk48`：အချိန်နှင့်တစ်ပြေးညီ အရာဝတ္ထုနှင့် မြေမျက်နှာသွင်ပြင် အပ်ဒိတ်ဖရိမ် ၁,၀၀၀

## စမ်းသပ်တန်ဖိုးရယူမှု

Native နှင့် Wasm-GC တို့တွင် release အခြေခံစွမ်းဆောင်ရည်ကို သီးသန့်လုပ်ဆောင်သည်：

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

ကုဒ်ပြန်ဖွင့်-ပိတ်အားလုံး၏ အတည်ပြုမှုနှင့် `@bench` မြန်နှုန်းစစ်ဆေးမှုကို လုပ်ဆောင်သည်：

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## စွမ်းဆောင်ရည်ခွဲခြမ်းစိတ်ဖြာမှုနှင့် ဂရပ်ဖ်ဖန်တီးမှု

Native Time Profiler ၏ အပူပိုင်းနမူနာများကို စုဆောင်းသည်（macOS `xctrace`）：

```bash
moon run --release --target native --profile icode/bench
```

Wasm-GC စာသားအလယ်အလတ်ကုဒ်（WAT）ကို တင်ပြ၍ အတွင်းပိုင်းပေါင်းစပ်မှုနှင့် နယ်နိမိတ်စစ်ဆေးမှုများကို ခွဲခြမ်းစိတ်ဖြာသည်：

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

ကျမ်းသိုလှောင်းသုံးခုနှိုင်းယှဉ် SVG ဂရပ်ဖ်ကို ဒေသတွင်းကြည့်ရှုခြင်း သို့မဟုတ် တင်သွင်း၍ စမ်းသပ်တန်ဖိုးရယူမှုစာတမ်းကို အပ်ဒိတ်လုပ်သည်：

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
