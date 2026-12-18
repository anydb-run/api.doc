# anydb/icode

Native (LLVM) နှင့် Wasm-GC target နှစ်ခုအတွက် ရည်ရွယ်သော MoonBit ကော်လံပုံစံ ဘိုင်နာရီ serialization နှင့် deserialization လိုင်ဘရာရီဖြစ်ပြီး Rust ဗားရှင်း `icode` နှင့် JS ဗားရှင်း `@i18n.site/icode` တို့နှင့် little-endian wire protocol အရ ဘိုင်တ်ချင်းချင်း အပြန်အလှန်သုံးနိုင်သည်။

အမျိုးသားတူ field များကို ကော်လံအလိုက် ပြန်လည်စီစဉ်ပြီး bit compression၊ PFOR exception patching၊ string segmented dictionary နှင့် v128 SIMD / scalar channel များကို ပေါင်းစပ်သုံးထားသဖြင့် throughput မြင့်မားခြင်းနှင့် encoded size သေးငယ်ခြင်း နှစ်ရပ်စလုံးကို ထိန်းသိမ်းထားသည်။

## တပ်ဆင်ခြင်းနှင့် ပြင်ဆင်ချက်

ပရောဂျက်တွင် runtime dependency များကို ထည့်သွင်းပြီး code generation CLI tool ကို တပ်ဆင်ပါ -

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

encode/decode လုပ်ရမည့် package directory တွင် `moon.pkg` ကို configure ထားပါ (MoonBit external tool property namespace `#icode.*` ကို အသုံးပြုထားသဖြင့် compiler မှ warning တစ်ခုမှ မပေးဘဲ warning များကို disable လုပ်ရန် မလိုပါ)：

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## အမြန်စတင်ခြင်း

struct သို့မဟုတ် enum ပေါ်တွင် `#icode._` ကို annotate ထားပါ (သို့မဟုတ် `#icode.encode` / `#icode.decode` ကို သီးသန့် annotate ထားနိုင်ပါ)：

```moonbit
#icode._
pub enum Kind {
  Sensor
  Gateway
}

#icode._
pub struct Metric {
  id : UInt
  kind : Kind
  label : String
  value : Float
}
```

`icode-gen` ကို run လုပ်၍ အတူတူ directory တွင် `*.icode.mbt` encode/decode code များကို generate လုပ်ပါ (CI check mode တွင် `icode-gen --check` ကို သုံးပါ) -

```bash
icode-gen
icode-gen --check
```

business code တွင် တိုက်ရိုက် serialize သို့မဟုတ် deserialize လုပ်ပါ -

```moonbit
// တိုက်ရိုက် encode နှင့် decode
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// output buffer ကို ပြန်လည်သုံးပြီး memory allocation ကို လျှော့ချခြင်း
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// ကိုယ်တိုင်သတ်မှတ်ထားသော decode length limit (မကောင်းသော မမှန်သည့် input များမှ ကာကွယ်ရန်)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## module ဖွဲ့စည်းပုံ

- `anydb/icode/lib` - အဓိက ကော်လံပုံစံ ဘိုင်နာရီ runtime (`Encode`၊ `Decode`၊ `Out`၊ `IcodeError`၊ SIMD နှင့် scalar compression decoder များ)
- `anydb/icode/ast`：`moonbitlang/parser` အပေါ် အခြေခံထားသော `#icode.*` syntax parser နှင့် code generator library
- `anydb/icode/icode-gen` - တစ်ခန်းတည်း executable ဖြစ်သော code generation tool `icode-gen` ဖြစ်ပြီး source code ကို scan လုပ်ကာ `*.icode.mbt` generate လုပ်သည်။

## စွမ်းဆောင်ရည် စမ်းသပ်ချက်

`log`၊ `mesh`၊ `minecraft_savedata`၊ `mk48` benchmark စု ၄ ခုအပေါ် အခြေခံ၍ Native (Apple M2 Max) နှင့် Wasm-GC (moonrun release) တွင် official `moonbitlang/protobuf` နှင့် `@json` တို့ကို နှိုင်းယှဉ်ပါ -

- `moonbitlang/protobuf` နှင့် နှိုင်းယှဉ်ပါက：target နှစ်ခုစလုံးတွင် serialization geometric mean throughput 16.5x တိုးတက် (Native 31.0x၊ Wasm-GC 8.8x)၊ deserialization 10.8x တိုးတက် (Native 8.9x၊ Wasm-GC 13.0x)၊ မူလ size 57.5% လျော့ကျ
- `core/json` နှင့် နှိုင်းယှဉ်ပါက：target နှစ်ခုစလုံးတွင် serialization geometric mean throughput 23.6x တိုးတက် (Native 33.1x၊ Wasm-GC 16.8x)၊ deserialization 28.8x တိုးတက် (Native 26.7x၊ Wasm-GC 31.1x)၊ မူလ size 87.6% လျော့ကျ

![MoonBit serialization နှင့် deserialization throughput နှိုင်းယှဉ်ချက် (Native နှင့် Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit encoded size နှိုင်းယှဉ်ချက် (icode၊ moonbitlang/protobuf၊ JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
