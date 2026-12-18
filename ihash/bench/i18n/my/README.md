# ihash/bench

ကရစ်ပတိုဂရဖီ မဟုတ်သော မြန်နှုန်းမြင့် hash နှင့် key stream ထုတ်လုပ်မှု benchmark suite တစ်ခုဖြစ်ပြီး [ihash](https://github.com/anydb-run/api/tree/main/ihash) ၏ throughput ကို MoonBit standard library ၏ `Hasher` နှင့် Rust reference implementation တို့နှင့် နှိုင်းယှဉ်သည်။

## Run လုပ်နည်း

Native သို့မဟုတ် Wasm-GC ပေါ်တွင် release benchmark ကို run ပါ：

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Rust နှိုင်းယှဉ်အုပ်စုနှင့် MoonBit cross-target comprehensive benchmark ကို run ပါ：

```bash
bun ./ihash/bench/script/run.js
```

နှိုင်းယှဉ်ချက် SVG ဇယားများကို preview ကြည့်ရှုခြင်း သို့မဟုတ် generate လုပ်ခြင်းနှင့် performance profiling ကို run ပါ：

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Benchmark အချက်များ

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`：မတူညီသော input byte အလျားများအောက်တွင် `@ihash.hash64` နှင့် standard library `Hasher` တို့၏ digest throughput နှိုင်းယှဉ်ချက်
- `stream_1m`：`@ihash.Stream::fill` ဖြင့် 1 MiB pseudo-random key stream ကို ဆက်တိုက်ထုတ်လုပ်ခြင်း၏ throughput
