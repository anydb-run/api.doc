Apple M2 Max (ARM64) နှင့် AMD Ryzen AI Max+ 395 (x86_64) အပေါ် အခြေခံ၍၊ default canvas size အောက်တွင် `@captcha` (Native C/SIMD နှင့် Wasm-GC) နှင့် Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) တို့၏ generation, rendering နှင့် verification throughput ကို နှိုင်းယှဉ်သည်：

![MoonBit captcha နှင့် Rust captcha_verify throughput နှိုင်းယှဉ်ချက်](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- ဖြစ်ပေါ်စေမှု pipeline တစ်ခုလုံးတွင် particle rendering နှင့် dynamic WebP encoding time cost များကို သီးခြားစီ တွက်ချက်ထားပြီး၊ Native backend တွင် struct array particle phase, NEON / AVX2 ambient light rendering နှင့် branch-free light spot aliasing ကို အသုံးပြုထားသည်
- Hint coordinate derivation (`targets`) နှင့် click verification (`verify`) တို့တွင် BLAKE3 နှင့် WyRand state calculation များသာ ပါဝင်ပြီး၊ pixel buffer ကို encode သို့မဟုတ် decode လုပ်ရန် မလိုအပ်ပါ
- Wasm-GC နှင့် Native တို့သည် တူညီသော configuration, salt value နှင့် seed အောက်တွင် coordinate တစ်ခုချင်းစီအတွက် တူညီသော hit position များကို ထုတ်လုပ်သည်
