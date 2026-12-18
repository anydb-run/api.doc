[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) တွင်ပါသော ဒေတာအစုလေးခု (`log`၊ `mesh`၊ `minecraft_savedata`၊ `mk48`) ကို အသုံးပြု၍ Native (Apple M2 Max) နှင့် Wasm-GC (moonrun release) နှစ်မျိုးစလုံးတွင် `icode` ကို တရားဝင် `moonbitlang/protobuf` နှင့် စံ library `@json` တို့နှင့် နှိုင်းယှဉ်သည် —

- `moonbitlang/protobuf` နှင့် နှိုင်းယှဉ်ပါက၊ ပန်းတိုင်နှစ်ခုစလုံးအတွက် serialization ၏ ဂျီအိုမက်ထရစ်ပျမ်းမျှ throughput သည် 16.5x တိုးတက်ပြီး deserialization သည် 10.8x တိုးတက်ကာ မူလအရွယ်အစားမှာ 57.5% လျော့ကျသည်
- `core/json` နှင့် နှိုင်းယှဉ်ပါက၊ ပန်းတိုင်နှစ်ခုစလုံးအတွက် serialization ၏ ဂျီအိုမက်ထရစ်ပျမ်းမျှ throughput သည် 23.6x တိုးတက်ပြီး deserialization သည် 28.8x တိုးတက်ကာ မူလအရွယ်အစားမှာ 87.6% လျော့ကျသည်

![MoonBit ၏ serialization နှင့် deserialization throughput နှိုင်းယှဉ်ချက် (Native နှင့် Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit အင်ကုဒ်အရွယ်အစားနှိုင်းယှဉ်ချက်（icode、moonbitlang/protobuf、JSON）](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native（Apple M2 Max · aarch64 · SIMD）

- `moonbitlang/protobuf` နှင့် နှိုင်းယှဉ်ပါက ဂျီအိုမက်ထရစ်ပျမ်းမျှ throughput တိုးတက်မှု: serialization 31.0x၊ deserialization 8.9x
- `core/json` နှင့် နှိုင်းယှဉ်ပါက ဂျီအိုမက်ထရစ်ပျမ်းမျှ throughput တိုးတက်မှု: serialization 33.1x၊ deserialization 26.7x

- `log` (structured log 10,000 ခု): serialization throughput မှာ `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s ဖြစ်ပြီး deserialization throughput မှာ `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s ဖြစ်သည်
- `mesh` (3D တြိဂံ 25,000 ခု): serialization throughput မှာ `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s ဖြစ်ပြီး deserialization throughput မှာ `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s ဖြစ်သည်
- `minecraft_savedata` (nested player profile 500 ခု): serialization throughput မှာ `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s ဖြစ်ပြီး deserialization throughput မှာ `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s ဖြစ်သည်
- `mk48` (entity update 1,000 ခု): serialization throughput မှာ `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s ဖြစ်ပြီး deserialization throughput မှာ `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s ဖြစ်သည်

### Wasm-GC（moonrun · release）

- `moonbitlang/protobuf` နှင့် နှိုင်းယှဉ်ပါက ဂျီအိုမက်ထရစ်ပျမ်းမျှ throughput တိုးတက်မှု: serialization 8.8x၊ deserialization 13.0x
- `core/json` နှင့် နှိုင်းယှဉ်ပါက ဂျီအိုမက်ထရစ်ပျမ်းမျှ throughput တိုးတက်မှု: serialization 16.8x၊ deserialization 31.1x

- `log` (structured log 10,000 ခု): serialization throughput မှာ `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s ဖြစ်ပြီး deserialization throughput မှာ `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s ဖြစ်သည်
- `mesh` (3D တြိဂံ 25,000 ခု): serialization throughput မှာ `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s ဖြစ်ပြီး deserialization throughput မှာ `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s ဖြစ်သည်
- `minecraft_savedata` (nested player profile 500 ခု): serialization throughput မှာ `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s ဖြစ်ပြီး deserialization throughput မှာ `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s ဖြစ်သည်
- `mk48` (entity update 1,000 ခု): serialization throughput မှာ `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s ဖြစ်ပြီး deserialization throughput မှာ `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s ဖြစ်သည်

### အင်ကုဒ်အရွယ်အစားနှင့် deterministic summary

- `log`（ဖွဲ့စည်းပုံရှိ log ၁၀,၀၀၀ ခု）：`icode` 351.4 KiB（359805 B၊ fnv64 `4656c3b0436bcfb2`），`protobuf` 864.9 KiB（သက်သာ 59.4%），`json` 1.76 MiB（သက်သာ 80.5%）
- `mesh`（3D တြိဂံ ၂၅,၀၀၀ ခု）：`icode` 1.00 MiB（1050106 B၊ fnv64 `cdc60e698f493558`），`protobuf` 1.67 MiB（သက်သာ 40.0%），`json` 7.47 MiB（သက်သာ 86.6%）
- `minecraft_savedata`（အတွင်းထည့်သွင်းထားသော ကစားသမားဖိုင် 500 ခု）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（72.0% သက်သာ），`json` 1.64 MiB（90.0% သက်သာ）
- `mk48`（အရာဝတ္ထုအပ်ဒိတ် 1,000 ခု）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（သက်သာ 52.2%），`json` 9.21 MiB（သက်သာ 90.9%）
