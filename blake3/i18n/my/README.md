# blake3

BLAKE3 ကိုယ်ရေးကိုယ်တာဟေးချ်နှင့် အစိတ်အပိုင်း Merkle သားနီးစင် မှန်ကန်မှုစစ်ဆေးရေး လက်စွဲတစ်ခုဖြစ်ပြီး၊ Rust [b3_tree](https://github.com/u220/b3_tree) စံချိန်စံညွှန်းနှင့် အင်တာဖေ့စ်များနှင့် အပြုအမူများကို ကိုက်ညီသည်။

တစ်ကြိမ်တည်း ဟေးချ်ခြင်း၊ စီးဆင်းမှုဖြင့် တိုးတက်အနှစ်ချုပ်ခြင်း၊ XOF မိမလိုက်သည့်အလျား တိုးချဲ့ထွက်နှိုင်းခြင်း၊ တံခွန်သတင်းအချက်အလက် အတည်ပြုခြင်း၊ အကြောင်းအရာတံခွန်ထုတ်ယူခြင်း၊ အစိတ်အပိုင်းတစ်ခုစီ၏ ဟေးချ်ပြန်ခေါ်မှုနှင့် စီးဆင်းမှုအစိတ်အပိုင်းပေါင်းစည်းခြင်း (`Merger`) တို့ကို ပံ့ပိုးသည်။ Native ပစ်မှတ်တွင် ARMv8 NEON နှင့် x86_64 AVX-512F+BW / AVX2 ကို လည်ပတ်ချိန်ဖြန့်ဝေမှု C အပိုဆောင်းများကို ဖွင့်ထားပြီး၊ Wasm ပစ်မှတ်တွင် SIMD128 တန်းပြိုင်ဖိသိပ်မှုကို ဖွင့်ထားကာ၊ Wasm-GC နှင့် JS ပစ်မှတ်များတွင် သုညခွဲခြားစွဲကိရိယာ စကေလာ register အကောင်အထည်ဖော်မှုကို လည်ပတ်စေသည်။

## အသုံးပြုပုံ နမူနာ

`moon.pkg` တွင် ထည့်သွင်းခေါ်ဝေါ်ပါ:

```moonbit
import {
  "anydb/api/blake3",
}
```

စံအနှစ်ချုပ်၊ တံခွန်ဟေးချ်နှင့် အစိတ်အပိုင်းအလိုက် တိုးတက်ပေါင်းစည်းမှုကို တွက်ချက်ခြင်း:

```moonbit
// စံတစ်ခါတည်း ဟက်ရှ် နှင့် အပိုင်းချ ဟက်ရှ်
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// မြည်သောသတင်းအချက်အလက် အတည်ပြုခြင်း နှင့် ပတ်သက်မှု မြည်သောသတင်းအချက်အလက် ထုတ်ယူခြင်း
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// အစိတ်အပိုင်းတစ်ခုစီ၏ ဟေးချ်ကို တစ်ကြိမ်တည်း ထွက်နှိုင်းပေးပြီး၊ အကျပ်အတည်းမှဆက်လက်တင်ခြင်းနှင့် အစိတ်အပိုင်းစစ်ဆေးမှုအတွက် အသုံးပြုသည်
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// ရွေ့ထားသောနေရာရှိ ဒေတာအစိတ်အပိုင်းတစ်ခု၏ ဟေးချ်ကို သီးသန့်တွက်ချက်ပြီး၊ ထို့နောက် အစဉ်လိုက်ပေါင်းစည်းကာ မူလဟေးချ်ကို ပြန်လည်ဖန်တီးသည်
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

စီးဆင်းမှုဖြင့် တိုးတက်ဟေးချ်ခြင်း၊ အစိတ်အပိုင်းတစ်ခုစီ၏ ဟေးချ်ပြန်ခေါ်မှုနှင့် စီးဆင်းမှုမူလဟေးချ်ပေါင်းစည်းခြင်း:

```moonbit
// စံစီးဆင်းမှုရေးသွင်းခြင်းနှင့် ပြုပြင်ထုတ်ပေးမှု (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// စီးဆင်းမှုဖြင့် ရေးသွင်းပြီး အစိတ်အပိုင်းနယ်နိမိတ်တွင် ဟေးချ်ပြန်ခေါ်မှုကို လှုံ့ဆော်သည်
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// စီးဆင်းမှုပေါင်းစည်းကိရိယာကို အသုံးပြု၍ ဟေးချ်များကို အစဉ်လိုက်ထည့်သွင်းကာ မူလဟေးချ်ကို ပြန်လည်ဖန်တီးသည်
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## ပေါင်းစပ်အင်္ဂါရပ် ရှင်းလင်းချက်

### အခြေခံ အကျဉ်းချုပ်နှင့် မြည်သောသတင်းအချက်အလက် ပုံစံ

- `empty_hash()`: အဝင်အချက်မဲ့ empty input နှင့်သက်ဆိုင်သော စံ BLAKE3 အနှစ်ချုပ်ကို ပြန်ပေးသည်
- `hash(data)`: `BytesView` ၏ စံအနှစ်ချုပ်ကို တွက်ချက်သည်
- `hash_xof(data, out_len)`: သတ်မှတ်ထားသော byte အလျားဖြင့် ပြုပြင်ထုတ်ပေးနိုင်သော အကျဉ်းချုပ်ကို ဖန်တီးသည်
- `keyed_hash(key, data)`: တံခွန်ကို အသုံးပြု၍ BLAKE3-MAC ကို တွက်ချက်သည်
- `derive_key(context, key_material)`: ဒိုမိန်းခွဲခြားရေးအကြောင်းအရာစာတန်းအပေါ်အခြေခံ၍ တံခွန်ကို ထုတ်ယူသည်
- `hash_uint64_block(m0, ..., m15, block_len)`: သတင်းအချက်အလက် register များထဲသို့ထည့်ထားသော အစိတ်အပိုင်းတစ်ခုကို သုညခွဲခြားစွဲကိရိယာဖြင့် ဖိသိပ်ပြီး little-endian စဉ်လိုက် ပထမ 64-ဘစ် ကိန်းဂဏန်းကို ပြန်ပေးသည်

### အစိတ်အပိုင်းသားနီးစင်နှင့် တန်းပြိုင်ပေါင်းစည်းမှု

- `hash_with(data, on_block, block_size?)`: 2 ၏ power အလိုက် အစိတ်အပိုင်းအရွယ်အစားဖြင့် လှည့်ပတ်ကာ အစိတ်အပိုင်းတစ်ခုစီ၏ `(offset, block_len, sub_hash)` ကို ထွက်နှိုင်းပေးပြီး မူလဟေးချ်ကို ပြန်ပေးသည်
- `hash_blocks(data, block_size?)`: `(root_hash, block_hashes)` tuple ကို ပြန်ပေးသည်
- `part_hash(offset, is_only, data, block_size?)`: `offset` နှင့်အညှိထားသောနေရာရှိ ဒေတာအစိတ်အပိုင်းတစ်ခု၏ ဟေးချ်ကို သီးသန့်တွက်ချက်သည် (စုစုပေါင်းအလျားသည် အစိတ်အပိုင်းတစ်ခု၏အလျားထက် မကျော်လွန်ပါက `is_only = true` ဟုသတ်မှတ်သည်)
- `merge_root(hashes)`: အစဉ်လိုက်ဖွဲ့စည်းထားသော အစိတ်အပိုင်းတစ်ခုစီ၏ ဟေးချ်များကို တစ်ကြိမ်တည်းပေါင်းစည်းကာ မူလအနှစ်ချုပ်ကို ပြန်လည်ဖန်တီးသည်
- `Merger`: `Merger()`၊ `push(sub_hash)`၊ `finalize()`၊ `reset()`၊ `count()`၊ `is_empty()` — စီးဆင်းမှုဖြင့် တိုးတက်ပေါင်းစည်းရာ ဟေးချ်များ

### စီးဆင်းမှုအခြေပြု တိုးတက်တွက်ချက်ခြင်းနှင့် ကိန်းသေများ

- `Hasher(block_size?)`၊ `Hasher::keyed(key, block_size?)`၊ `Hasher::derive_key(context, block_size?)`၊ `Hasher::with_callback(on_block, block_size?)` — စီးဆင်းမှုဟေးချ်ကိရိယာအမျိုးအစားများကို ဖွဲ့စည်းခြင်း
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()` — `BytesView` ဒေတာကို တိုးတက်ထည့်သွင်းခြင်း၊ အနှစ်ချုပ်ကိုထုတ်ယူခြင်း သို့မဟုတ် အခြေအနေကို ပြန်လည်သတ်မှတ်ခြင်း
- `OUT_LEN`၊ `KEY_LEN`၊ `CHUNK_LEN`၊ `MIN_SIZE` — စံအလျားကိန်းသေများ
- `Blake3Error`: `InvalidBlockSize`၊ `InvalidOffset`၊ `InvalidLength`၊ `message()` နည်းလမ်းကို ပံ့ပိုးပေးသည်

## စွမ်းဆောင်ရည် အကဲဖြတ်ခြင်း

${ ./bench.md }

စမ်းသပ်မှု source code နှင့် ပုံဆွဲ script များကို [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) တွင် ကြည့်ရှုနိုင်သည်။
