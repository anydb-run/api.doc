# ihash

AES round function နှင့် အလွှာတစ်ပြေးညီ SIMD tree folding ကို အခြေခံထားသော အမြန်နှုန်းမြင့် hash、XOF နှင့် jump-able key stream library ဖြစ်ပြီး Rust [ihash](https://github.com/u220/ihash) protocol ၏ behavior နှင့် တူညီကာ backend target တစ်ခုစီ၏ output bit များလည်း တစ်ထပ်တည်းဖြစ်သည်။

Native target တွင် ARMv8 Crypto AES နှင့် x86_64 AVX-512 VAES / AES-NI ကို အသုံးပြုသည် (runtime dispatch၊ hardware instruction မပါဝင်သော processor အတွက် scalar fallback ဖြင့် compatibility ပေးထားသည်)၊ Wasm target တွင် SIMD128 VPERM AES ကို enable ပြုလုပ်ထားပြီး Wasm-GC နှင့် JS target များတွင် zero-heap-allocation T-Table AES ဖြင့် run ပြုလုပ်ကာ multi-width digest、`Hasher` incremental hash နှင့် `seek` / `fork` ကို support ပြုသော `Stream` key stream reader များကို ပေးထားသည်။

## ဥပမာအသုံးပြုနည်း

`moon.pkg` တွင် import လုပ်ပါ:

```moonbit
import {
  "anydb/api/ihash",
}
```

bit width မျိုးစုံရှိသော digest များကို တွက်ချက်ခြင်း、incremental write နှင့် deterministic key stream များကို derive လုပ်ခြင်း:

```moonbit
// 64-bit နှင့် 256-bit digest များကို တစ်ကြိမ်တည်းတွက်ချက်ခြင်း
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// scalar မျိုးစုံနှင့် byte slice များကို incremental streaming write ဖြင့် input ပြုလုပ်ခြင်း
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// random seek နှင့် fork ပြုလုပ်နိုင်သော key stream ဖန်တီးခြင်း
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## API ရှင်းလင်းချက်

### Digest တွက်ချက်ခြင်း

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: zero-copy `BytesView` ကို လက်ခံပြီး `seed` ကို ရွေးချယ်၍ specify လုပ်နိုင်ကာ bit width မျိုးစုံရှိသော little-endian digest များကို တွက်ချက်သည်
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: `FixedArray[Byte]` အတွက် zero-copy digest interface ဖြစ်သည်

### Incremental write နှင့် streaming key

- `Hasher`: `Hasher(seed?)`၊ `reset()`၊ `write_byte`၊ `write_uint16`၊ `write_uint32`၊ `write_uint64`၊ `write_uint128`၊ `update(view)`၊ `finalize`၊ `finalize_uint128`
- `Stream`: `Stream(data, seed?)`၊ `from_root(root)`၊ `root()`၊ `position()`၊ `seek(pos)`၊ `fork(label)`၊ `fill(dst, offset?, length?)`၊ `fill_uint64(dst, offset?, length?)`၊ `xor_in_place(buf, offset?, length?)`၊ `next_uint64()`

## Benchmark

${ ./bench.md }

Benchmark source code နှင့် plot script များကို [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) တွင် ကြည့်နိုင်သည်။
