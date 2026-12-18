Apple M2 Max（ARM64 / ARMv8 NEON）နှင့် AMD Ryzen AI Max+ 395（x86_64 / AVX2 + AVX-512）အခြေခံ၍ `@color` နှင့် C `libwebp` တို့၏ SD နှင့် HD မြှင့်တင်ချက်များတွင် RGB8 / RGBA8 နှင့် YUV420 အပြန်အလှန်ပြောင်းလဲခြင်း၊ ဒွိရေးဇာတ်မျဉ်း အရောင်အတွင်းမြှင့်တင်ခြင်း (bilinear chroma upsampling) တို့၏ throughput ကို နှိုင်းယှဉ်ခြင်း:

![MoonBit color နှင့် C libwebp throughput နှိုင်းယှဉ်ပုံ](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- ရှေ့သို့ပြောင်းလဲခြင်း（`rgb_to_yuv_512` နှင့် `rgba_to_yuv_1080p`）：ပီကဆဲလ်အစုလိုက် ဗက်တာလှမ်းရှင်ခြင်းနှင့် ကိန်းပြည့် fixed-point မက်ထရစ်မြှောက်-ပေါင်းတို့ကို အသုံးပြုထားပြီး၊ Native backend သည် NEON နှင့် AVX2 အောက်တွင် chroma subsample ကို ပေါင်းစပ်လိုက်ပါသည်
- နောက်ပြန် bilinear အပ်-သမ်ပယ်（`yuv_to_rgb_512` နှင့် `yuv_to_rgba_1080p`）：`libwebp` တွင် `WebPPictureYUVAToARGB` ကိုးကားလမ်းကြောင်းနှင့် နှိုင်းယှဉ်ပြီး၊ BT.601 output bit consistency ကို ထိန်းသိမ်းထားသည်
- Wasm-GC target သည် branchless LUT lookup နှင့် scanline unrolling ဖြင့် ပီကဆဲလ်တစ်ခုချင်းစီ မြှောက်-ဖြတ်ခြင်းကို အစားထိုးထားပြီး၊ cross-platform determinism နှင့် execution speed ကို ဟန်ချက်ညီစေသည်
