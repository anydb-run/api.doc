# buf/bench

အမြင့်ဆုံး စွမ်းဆောင်ရည်ရှိသော ဘိုက်ဘာဘာ နှင့် ဇီရို-ကော်ပီ စကင်ဖတ် စံစစ်ဆေးမှု စက်အစုံ၊ [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` နှင့် `ReadBuf`) ကို စံကျမ်း `@buffer.Buffer`၊ `BytesView` နှင့် စကေလာ ဖတ်ရှင်းမှုများနှင့် နှိုင်းယှဉ်သည်။

## လည်ပတ်နည်း

Native သို့မဟုတ် Wasm-GC အောက်တွင် release စံစစ်ဆေးမှုကို လည်ပတ်ပါ：

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

စံစစ်ဆေးမှု စာမူမှတစ်ဆင့် လည်ပတ်ကာ နှိုင်းယှဉ်ဇယား သို့မဟုတ် စွမ်းဆောင်ရည် အဓိကအချက်များကို ခွဲခြမ်းစိတ်ဖြာ ထုတ်ပေးပါ：

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## အကဲဖြတ်မည့်အချက်များ

- `push_u32_le_4k` / `push_u64_le_4k`：လေးစင်းစနစ် 32 ဘစ် နှင့် 64 ဘစ် အမှတ်မဲ့ ကိန်းများကို အစုလိုက် ရေးသွင်းခြင်း
- `push_bytes_64k` / `push_utf8_4k`：ဘိုက်ချပ်ကြီးများကို ထပ်တိုးခြင်း နှင့် ASCII/UTF-8 စာတန်းများကို ကုဒ်ပြောင်း ရေးသွင်းခြင်း
- `frame_mux_4k`：အလျားကို နောက်ပြန်ဖြည့်သွင်းခြင်း (`patch_uint32_le`) ပါသော ဖရိမ်များစွာသော ဘိုင်နာရီ ထုပ်များကို ပေါင်းစပ် ရေးသွင်းခြင်း
- `find_byte_4k` / `find_crlf_4k`：`ReadBuf` ဖြင့် တစ်ဘိုက်တစ်ခု (`\n`) နှင့် မျဉ်းဖြတ်လက္ခဏာ (`\r\n`) ကို အလျင်မြန်စွာ စကင်ဖတ်ခြင်း
- `parse_i64_64x18`：`ReadBuf::parse_ascii_int64` ဖြင့် ASCII ဆယ်ဂဏန်း ကိန်းများကို အစုလိုက် ဖတ်ရှင်းခြင်း
