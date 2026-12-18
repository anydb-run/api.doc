Apple M2 Max (ARM64 / ARMv8 NEON) နှင့် AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2) ပေါ်တွင် `@blake3`၊ တရားဝင် Rust `blake3` နှင့် [b3_tree](https://github.com/u220/b3_tree) တို့ကို ဆက်တိုက် input၊ block သစ်ကိုင်း (`hash_blocks`) နှင့် မိဘ node ပေါင်းစည်းမှု (`merge_root`) တွင် throughput နှိုင်းယှဉ်ခြင်း-

![MoonBit blake3 နှင့် Rust blake3၊ b3_tree တို့၏ throughput နှိုင်းယှဉ်ချက်](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- သတင်းအတိုများ (`hash_64b` မှ `hash_1k` အထိ) - block တစ်ခုတည်းအတွက် scalar register လမ်းကြောင်းဖြင့် တိုက်ရိုက် compress လုပ်ခြင်းဖြင့် scheduling နှင့် SIMD ဖြည့်သွင်းမှု latency ကို ရှောင်ရှားသည်
- block များနှင့် သတင်းကြီးများ (`hash_16k` မှ `hash_4m` အထိ) - Native target သည် runtime တွင် processor feature များအလိုက် ARMv8 NEON သို့မဟုတ် x86 AVX2 / AVX-512 block များစွာ parallel compression kernel များကို ဖြန့်ဝေသည်
- `hash_blocks_4m` နှင့် `merge_root` - သတ်မှတ် size ဖြင့် Merkle သစ်ကိုင်းများကို ခွဲခြားခြင်းနှင့် incrementally ပေါင်းစည်း root digest တို့၏ throughput ကို ခန့်မှန်းခြင်း၊ output သည် `b3_tree` spec နှင့် byte-level တွင် ကိုက်ညီစေသည်
- Wasm-GC target တွင် scalar register လမ်းကြောင်းများကို အသုံးပြုခြင်းဖြင့် cross-platform portability နှင့် output တစ်သမတ်တည်းဖြစ်မှုတို့ကို ဟန်ချက်ညီစေသည်
