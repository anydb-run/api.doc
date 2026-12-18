Apple M2 Max (ARM64 / macOS) နှင့် AMD Ryzen AI Max+ 395 (x86_64 / Linux) အခြေခံ၍ Native နှင့် Wasm-GC release target များအောက်တွင် `@buf.ByteBuf`၊ `@buf.ReadBuf` နှင့် MoonBit တရားဝင်စံပြစာသေတ္တာ `@buffer.Buffer` (`moonbitlang/core/buffer`) တို့၏ ဖတ်/ရေးနှင့် စောင်ထုပ် throughput ကို နှိုင်းယှဉ်ခြင်း-

![MoonBit buf နှင့် စံပြစာသေတ္တာ buffer throughput နှိုင်းယှဉ်ချက်](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` နှင့် `push_u64_le_4k`- little-endian ကိန်းပြည့်များကို ဆက်တိုက်ရေးသွင်းပြီး array တစ်ခုတည်း၏ အရွယ်အစားတိုးမြှင့်မှုမူနှင့် inline byte packing မှ ရေးသွင်းမှု overhead ကို စစ်ဆေးခြင်း
- `push_bytes_64k` နှင့် `frame_mux_4k`- slice အကြီးများကို ထပ်ဆောင်းခြင်း၊ ဦးခေါင်းပိုင်း ချိတ်ဆက်ခြင်း၊ placeholder ထားရှိခြင်းနှင့် `patch_uint32_le` မှ မူလနေရာပြန်ဖြည့်ခြင်း၏ reuse path ကို ဖုံးကွယ်ခြင်း
- `push_utf8_4k`- ASCII fast path မှတစ်ဆင့် encoding byte များကို တစ်လိုက်တည်း bulk copy လုပ်ပြီး character တစ်ခုချင်း scan လုပ်ခြင်းနှင့် ထပ်ခါထပ်ခါ အရွယ်အစားတိုးမြှင့်ခြင်းတို့ကို ရှောင်ရှားခြင်း
- `find_byte_4k` နှင့် `find_crlf_4k`- `ReadBuf` သည် SWAR word တစ်ခုအတွင်း byte mask ဖြင့် separator များကို ပြိုင်ဆွဲရှာဖွေပြီး byte တစ်ခုချင်း branch ယူဆောင်ရမှုကို လျှော့ချခြင်း
