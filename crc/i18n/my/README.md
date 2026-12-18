# crc

MoonBit ဖြင့်သာ ရေးသားထားသော cyclic redundancy check (CRC) လိုင်ဘရေရီဖြစ်ပြီး Native၊ Wasm-GC၊ Wasm နှင့် JS target များကို ထောက်ပံ့ပေးသည်။

CRC16-XMODEM၊ CRC16-CCITT-FALSE တို့ကို အတွင်းသွင်းထားပြီး၊ ပြိုင်တူ lookup table ဖြင့် မြှင့်တင်ထားသော CRC32 နှင့် CRC32C တို့ကိုလည်း ပံ့ပိုးပေးသည်။ ထို့ပြင် incremental streaming calculator နှင့် GF(2) matrix merge interface များကိုလည်း ပေးထားသည်။

## အသုံးပြုနမူနာ

`moon.pkg` တွင် ဝင်ရောက်ခေါ်ဆိုပါ။

```moonbit
import {
  "anydb/api/crc",
}
```

တစ်ကြိမ်တည်းဖြင့် တွက်ချက်ခြင်း သို့မဟုတ် အစိတ်အပိုင်းများအလိုက် incremental တွက်ချက်ပြီး checksum များကို ပေါင်းစပ်ခြင်း။

```moonbit
// CRC16-XMODEM၊ CRC32 နှင့် CRC32C တို့ကို တစ်ကြိမ်တည်းဖြင့် တွက်ချက်ခြင်း
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// အစိတ်အပိုင်းများအလိုက် incremental တွက်ချက်ပြီးနောက် reset လုပ်ကာ ပြန်လည်အသုံးပြုခြင်း
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// မူရင်းဒေတာမလိုဟုတ်ဘဲ ဒေတာအပိုင်းနှစ်ပိုင်း၏ checksum များကို ပေါင်းစပ်နိုင်သည်
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## အယ်လ်ဂိုရီသမ်နှင့် လုပ်ဆောင်ချက်များ

- interface အားလုံးသည် `BytesView` ကို လက်ခံပြီး၊ ခွဲဖတ်ရာတွင် copy လုပ်စရာမလိုပါ
- CRC32 နှင့် CRC32C တို့သည် slice-based lookup table main loop ကို အသုံးပြုပြီး၊ iteration တစ်ခုစီတွင် ဘိုက်အများအပြားကို တစ်ပြိုင်နက် process လုပ်ကာ ဒေတာအကြီးစားများ၏ throughput ကို မြှင့်တင်ပေးသည်
- `crc32_combine` နှင့် `crc32c_combine` တို့သည် GF(2) matrix fast exponentiation ကို အခြေခံထားပြီး အပိုင်းခွဲထားသော checksum များကို logarithmic time အတွင်း ပေါင်းစပ်ပေးသည်

## interface ရှင်းလင်းချက်

### 16-bit စစ်ဆေးခြင်း

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`：byte slice သို့မဟုတ် pure ASCII string တစ်ခုလုံး၏ CRC16-XMODEM ကို တစ်ကြိမ်တည်းဖြင့် တွက်ချက်ပေးသည် (initial value သည် အားလုံးသုညဖြစ်ပြီး cluster slot hashing တွင် အသုံးဝင်သည်)
- `crc16_ccitt(data)`：CRC16-CCITT-FALSE ကို တစ်ကြိမ်တည်းဖြင့် တွက်ချက်ပေးသည်
- `Crc16::xmodem()` / `Crc16::ccitt()`：incremental calculator တစ်ခုကို ဖန်တီးပေးပြီး `update(chunk)`၊ `finalize()` နှင့် `reset()` တို့နှင့်အတူ အသုံးပြုနိုင်သည်

### 32-bit စစ်ဆေးခြင်း

- `crc32(data)` / `crc32c(data)`：IEEE 802.3 နှင့် Castagnoli checksum များကို တစ်ကြိမ်တည်းဖြင့် တွက်ချက်ပေးသည်
- `Crc32::ieee()` / `Crc32::castagnoli()`：incremental calculator တစ်ခုကို ဖန်တီးပေးပြီး `update(chunk)`၊ `finalize()` နှင့် `reset()` တို့နှင့်အတူ အသုံးပြုနိုင်သည်
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`：အနီးတစ်နားရှိ ဒေတာအပိုင်းနှစ်ပိုင်း၏ checksum များကို ပေါင်းစပ်ကာ ချိတ်ဆက်ထားသော ဒေတာ၏ checksum အဖြစ် ပြန်လည်ပေးပို့သည်

source code နှင့် test များကို [crc](https://github.com/anydb-run/api/tree/main/crc) တွင် တွေ့မြင်နိုင်သည်။
