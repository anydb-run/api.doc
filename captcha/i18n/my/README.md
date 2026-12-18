# captcha

အလင်းရောင်အမှုန်များဖြင့် နှိပ်ရွေးသည့် CAPTCHA ဖန်တီးမှုနှင့် အတည်ပြုချက် လိုက်ဘရေရီ၊ Native၊ Wasm၊ Wasm-GC နှင့် JS ပစ်မှတ်များကို အတူတကွ ထောက်ပံ့သည်။

စိန်ခေါ်မှုပုံကို dynamic WebP အန်နီမေးရှင်းအဖြစ် ရန်ဒါလုပ်ပြီး အတွင်းပိုင်းတွင် [webp](https://github.com/anydb-run/api/tree/main/webp) ကို အကွင်ပြုကာ lossy animation encoding ပြုလုပ်သည်။ ထို့ပြင် [blake3](https://github.com/anydb-run/api/tree/main/blake3) ကို အသုံးပြု၍ deterministic key derivation နှင့် WyRand pseudo-random stream များဖြင့် stateless hit zones များကို Rust implementation နှင့် coordinate-by-coordinate တူညီမှုကို အာမခံသည်။

## အသုံးပြုပုံ နမူနာ

`moon.pkg` တွင် အောက်ပါအတိုင်း ထည့်သွင်းပါ။

```moonbit
import {
  "anydb/api/captcha",
}
```

CAPTCHA ကို ဖန်တီးပြီး interactive hints များကို ရန်ဒါလုပ်ကာ user clicks များကို async ပြောင်းလဲသိမ်းဆည်းခြင်းနှင့် အတည်ပြုခြင်း ပြုလုပ်သည်။

```moonbit
// I/O မပါဝင်သော pure function ပုံစံ (host ကိုယ်တိုင် async storage ကို ထိန်းချုပ်နိုင်သည့် အခြေအနေများအတွက် သင့်တော်သည်)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// host က async ရေးသိမ်းပြီး verify လုပ်ချိန်တွင် atomic delete seed လုပ်ကာ click coordinates များကို ပြန်စစ်ဆေးသည်။
@captcha.verify_clicks(cfg, salt, seed, clicks)

// async Store ပုံစံ (coroutine suspend ဖြင့် backend storage သို့ ချိတ်ဆက်နိုင်သည်)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// challenge ကို ဖန်တီးပြီး store သို့ async ရေးသွင်းသည် (ttl_s~ စက္ကန့်အဆင့် expiry time ပါဝင်သည်)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips သည် ordered SVG hint graphics များဖြစ်ပြီး ch.rounds[0].webp သည် dynamic WebP byte stream ဖြစ်သည်။

// verify လုပ်ချိန်တွင် atomic del(seed) consumption ကို trigger လုပ်ပြီး အတည်ပြုပြီးနောက် seed ကို ဖျက်ပစ်သည်။
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

သီးခြား function များဖြင့် hit zones များကို တွက်ချက်ခြင်း သို့မဟုတ် single-round challenge ကို ဖန်တီးခြင်း။

```moonbit
// verify points များကိုသာ တွက်ချက်ပြီး image rendering မလုပ်ပါ။
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// သတ်မှတ်ထားသော round တစ်ခု၏ interactive graphics များနှင့် dynamic WebP ကို သီးခြား ရန်ဒါလုပ်သည်။
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Interface ရှင်းလင်းချက်

### Async Storage စာချုပ်

- `Store`：coroutine async one-time challenge state storage trait ဖြစ်ပြီး `async fn put(Self, Bytes, ttl_s~ : Int32)` (seed နှင့် စက္ကန့်အဆင့် expiry time ကို ရေးသွင်းခြင်း) နှင့် `async fn del(Self, Bytes) -> Bool` (atomic delete လုပ်ပြီး seed မှန်ကန်မှု ရှိ/မရှိ ပြန်လည်ပေးခြင်း) တို့ ပါဝင်သည်။
- `MemStore(max_entries?, now_ms?)`：in-memory mapped `Store` reference implementation ဖြစ်ပြီး max entries limit နှင့် custom clock callback ကို ထောက်ပံ့သည်။

### ဖန်တီးမှုနှင့် အတည်ပြုမှု ဝင်ပေါက်များ

- `Config` / `Config::default()`：canvas အကျယ်အနံ၊ encoding quality၊ expiry time၊ round အရေအတွက် နှင့် hit tolerance တို့ကို configure လုပ်သည်။
- `create_challenge(cfg, salt, seed)`：I/O မပါဝင်သော pure function ဖြစ်ပြီး round အားလုံး ပါဝင်သော `Challenge` ကို ဖန်တီးသည်။
- `verify_clicks(cfg, salt, seed, clicks)`：I/O မပါဝင်သော pure function ဖြစ်ပြီး zero additional allocation ဖြင့် click coordinates များနှင့် circular region hit status များကို စစ်ဆေးသည်။
- `Captcha(store, salt, config?)`：deployment salt `salt`၊ optional `Config` နှင့် storage backend တို့ကို bind လုပ်ပြီး parameters များကို စစ်ဆေးသည်။
- `Captcha::create_with_seed(seed)`：async ဖြင့် `Challenge` ကို ဖန်တီးပြီး `put(seed, ttl_s~)` ဖြင့် `store` သို့ ရေးသွင်းသည်။
- `Captcha::verify(seed, clicks)`：atomic `del(seed)` consumption call ကို trigger လုပ်ပြီး click coordinates များကို စစ်ဆေးသည်။
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`：deterministic layout algorithm အရ `Target` အားလုံး (center နှင့် hit radius) ကို ပြန်လည်ပေးပြီး coordinate သည် hit ဖြစ်/မဖြစ်ကို ဆုံးဖြတ်သည်။
- `generate_round(cfg, salt, seed, round_idx)`：single `Round` image နှင့် SVG hints များကို သီးခြား ရန်ဒါလုပ်သည်။

### Constants များနှင့် Errors များ

- `SALT_LEN`၊ `SEED_LEN`၊ `DEFAULT_TTL_S`၊ `DEFAULT_MAX_SEEDS`၊ `MAX_ROUND`：salt length၊ seed length၊ default TTL၊ default max cached seeds နှင့် max rounds constraints များ ဖြစ်သည်။
- `CaptchaError`：`InvalidConfig`၊ `InvalidRound`၊ `InvalidLength`၊ `VerifyFail`၊ `Expired`၊ `WebpEncode`၊ `StoreError(String)` ပါဝင်ပြီး `message()` method ကို ပံ့ပိုးပေးသည်။

## Architecture ဒီဇိုင်း

- Deterministic cryptographic derivation：[blake3](https://github.com/anydb-run/api/tree/main/blake3) ၏ `hash_uint64_block` ကို အသုံးပြု၍ scalar register အတွင်း zero allocation ဖြင့် seed များကို derive လုပ်ပြီး `WyRand` နှင့် ပေါင်းစပ်ကာ cross-backend hit coordinates များ တူညီမှုကို အာမခံသည်။
- Daylight background နှင့် particle batch processing：particle distribution တွင် struct array များဖြင့် sine/cosine phase components များကို pre-compute လုပ်ထားသည်။ Native backend သည် C/SIMD extensions များဖြင့် ARM64 NEON နှင့် x86_64 AVX2 daylight rendering နှင့် branchless light-spot blending ကို speed up လုပ်ပေးပြီး အခြား backend များသည် scalar သို့မဟုတ် SWAR path ဖြင့် run လုပ်ကာ envelope box အရ invisible ranges များကို cull လုပ်သည်။

## Performance benchmark

${ ./bench.md }

Benchmark program နှင့် profiling configuration များကို [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench) တွင် ကြည့်ရှုနိုင်သည်။
