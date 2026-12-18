# icode/lib

MoonBit ကော်လံပုံစံ binary serialization နှင့် deserialization အဓိက library ဖြစ်သည်၊ Native (LLVM) နှင့် Wasm-GC target နှစ်မျိုးကို ရည်ရွယ်သည်။

တူညီသော field များကို ကော်လံအလိုက် ပြန်လည်စီစဉ် compress လုပ်ထားသဖြင့် အရွယ်အစားသေးငယ်မှုနှင့် throughput မြင့်မားမှု နှစ်ရပ်စလုံးကို ထိန်းသိမ်းထားပြီး Rust ဗားရှင်း `icode` ၏ little-endian line protocol နှင့် ကိုက်ညီသည်။

## စွမ်းဆောင်ရည်အကဲဖြတ်မှု

${ ./bench.md }

## တပ်ဆင်မှုနှင့် အသုံးပြုမှုဥပမာ

လိုအပ်ချက်များနှင့် ကုဒ်ထုတ်လုပ်မှုကိရိယာများကို တပ်ဆင်ပါ-

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

`moon.pkg` တွင် runtime ကို import လုပ်ပါ (`#icode.*` သည် MoonBit ၏ ပြင်ပကိရိယာ attribute namespace တွင် ပါဝင်ပြီး compiler warning မထွက်ပါ)-

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

struct သို့မဟုတ် enum ပေါ်တွင် `#icode._` marker ထည့်ပါ၊ `icode-gen` ကို run လုပ်ကာ `*.icode.mbt` encode/decode ကုဒ်များ ထုတ်လုပ်ပြီးနောက် တိုက်ရိုက်ခေါ်သုံးနိုင်ပါ-

```moonbit
// တိုက်ရိုက် encode နှင့် decode လုပ်ခြင်း
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// output buffer ကို ပြန်လည်အသုံးပြု၍ memory allocation ကို လျှော့ချခြင်း
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// malicious ဖြစ်ပုံမမှန်သော input များကို ကာကွယ်ရန် decode length limit ကို ကိုယ်ပိုင်သတ်မှတ်ခြင်း
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## အဓိက interface များ

- `encode`：`Encode` ကို implement လုပ်ထားသော value ကို deterministic little-endian byte stream အဖြစ် serialize လုပ်သည်
- `encode_with_out`：`Out` buffer ကို ပြန်လည်အသုံးပြု၍ serialize လုပ်သည်
- `decode`：default limit ဖြင့် `Decode` ကို implement လုပ်ထားသော value ကို decode လုပ်ပြီး မအောင်မြင်ပါက `IcodeError` ကို throw လုပ်သည်
- `decode_with_limit`：ကိုယ်ပိုင်သတ်မှတ်ထားသော ကော်လံအလျား limit ဖြင့် decode လုပ်သည်
- `Out::new` / `Out::clear`：ပြန်လည်အသုံးပြုနိုင်သော encoding buffer ကို ဖန်တီးခြင်းနှင့် reset လုပ်ခြင်း
- `IcodeError`：decode error enum (boundary ကျော်ခြင်း၊ မမှန်ကန်သော encoding၊ UTF-8 validation မအောင်မြင်ခြင်း၊ key ထပ်တလဲလဲခြင်း စသည်တို့ ပါဝင်သည်)
