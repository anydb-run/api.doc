# color/bench

RGB/RGBA နှင့် YUV420 အရောင်စပေ့စ်ပြောင်းလဲမှု စွမ်းဆောင်ရည်စံချိန်အစု၊ [color](https://github.com/anydb-run/api/tree/main/color) ၏ ကုဒ်ရေးခြင်းနှင့် ကုဒ်ဖျက်ခြင်း အမြန်နှုန်းကို တိုင်းတာပြီး `libwebp` C မူရင်းအခြေခံကိရိယာနှင့် နှိုင်းယှဉ်ထားသည်။

## လည်ပတ်နည်း

Native သို့မဟုတ် Wasm-GC အောက်တွင် MoonBit စံချိန်ကို လည်ပတ်ပါ။

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

`libwebp` C မူရင်းအစီအမေးကို ဘီလ်ဒ်လုပ်ပြီး လည်ပတ်ကာ MoonBit နှိုင်းယှဉ်စံချိန်ကို အကောင်အထည်ဖော်ပါ။

```bash
bun ./color/bench/script/run.js
```

နှိုင်းယှဉ် SVG ဂရပ်ဖကို ကြိုတင်ကြည့်ရှုခြင်း သို့မဟုတ် ဖန်တီးခြင်း၊ စွမ်းဆောင်ရည်ခွဲခြမ်းစိတ်ဖြာမှုကို လည်ပတ်ပါ။

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## စမ်းသပ်မှုပရောဂျက်များ

- `rgb_to_yuv_512`：အလယ်အလတ်အပေါင်းအဆ（512×384）RGB24 မှ YUV420 ပြင်ညီကုဒ်ရေးခြင်း
- `rgba_to_yuv_1080p`：Full HD（1920×1080）RGBA32 မှ YUV420 ပြင်ညီကုဒ်ရေးခြင်း
- `yuv_to_rgb_512`：အလယ်အလတ်အပေါင်းအဆ（512×384）YUV420 မှ RGB24 ပြန်လည်ဖော်ထုတ်ခြင်း
- `yuv_to_rgba_1080p`：Full HD（1920×1080）YUV420 မှ RGBA32 ပြန်လည်ဖော်ထုတ်ခြင်း
