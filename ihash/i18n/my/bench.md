Apple M2 Max（ARM64 / ARMv8 Crypto）နှင့် AMD Ryzen AI Max+ 395（x86_64 / AVX-512 VAES + AES-NI）ပေါ်တွင် `@ihash`၊ Rust [ihash](https://github.com/u220/ihash) နှင့် MoonBit စံပတ် `@builtin.Hasher` တို့ကို မတူညီသော အရွယ်အစား message များနှင့် CTR key stream padding အောက်တွင် throughput နှိုင်းယှဉ်ခြင်း：

![MoonBit ihash နှင့် Rust ihash၊ စံပတ် throughput နှိုင်းယှဉ်ချက်](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Message တို အပိုင်းအခြား（`hash_16b` မှ `hash_256b` အထိ）：calling convention၊ stack frame preparation နှင့် AES တစ်အကြိမ် folding ၏ fixed overhead ကို အဓိကတိုင်းတာခြင်း
- Message အလယ်အလတ်နှင့် အကြီး အပိုင်းအခြား（`hash_1k` မှ `hash_1m` အထိ）：Native target မှ multi-lane hardware instruction pipeline ဖြင့် input block များကို တစ်ပြိုင်နက် folding လုပ်ပြီး memory access နှင့် decode bandwidth အမြင့်ဆုံးအားကို အပြည့်အဝထွက်လွှတ်ခြင်း
- `stream_1m`：`Stream::fill` ကို hardware instruction များဖြင့် AES-CTR key stream ကို အစုလိုက်ထုတ်လုပ်သည့် output throughput ကို အကဲဖြတ်ခြင်း
- Wasm-GC target တွင် zero-heap-allocation T-Table AES အကောင်အထည်ဖော်မှုကို လည်ပတ်ပြီး Native နှင့် Rust reference implementation တို့နှင့် bit-exact ညီမျှမှုကို အာမခံခြင်း
