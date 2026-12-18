# captcha

ଫ୍ଲୋଇଙ୍ଗ-ଲାଇଟ୍ କଣିକା କ୍ଲିକ୍ କ୍ୟାପଚା ସୃଷ୍ଟି ଓ ପ୍ରମାଣୀକରଣ ଲାଇବ୍ରେରୀ, ଏକସାথে Native, Wasm, Wasm-GC ଓ JS ଟାର୍ଗେଟକୁ ସମର୍ତ୍ଥନ କରେ।

ଚ୍ୟାଲେଞ୍ଜ ଚିତ୍ରଗୁଡ଼ିକ ଡାଇନାମିକ୍ WebP ଆନିମେସନ ଭାବେ ରେଣ୍ଡର୍ ହୁଏ, ଅନ୍ତଃ [webp](https://github.com/anydb-run/api/tree/main/webp) ମାଧ୍ୟମରେ ହ୍ରାସକାରୀ ଆନିମେସନ ଏନକୋଡିଂ ସମ୍ପୂର୍ଣ୍ଣ ହୁଏ, ଏବଂ [blake3](https://github.com/anydb-run/api/tree/main/blake3) ନିର୍ଦ୍ଦିଷ୍ଟ ଟୁକୀ ଡିଏରିଭେସନ ଓ WyRand ମିଥ୍ୟା-ରାଣ୍ଡମ୍ ସ୍ତ୍ରୋମ ଦ୍ୱାରା ଅବସ୍ଥା-ମୁକ୍ତ ହିଟ୍ ଅଞ୍ଚଳ Rust ଅବ୍ୟବସ୍ଥା ସହିତ ସ୍ଥାନାଙ୍କ-ଦ୍ୱାରା-ସ୍ଥାନାଙ୍କ ସମାନତା ନିଶ୍ଚିତ କରେ।

## ବ୍ୟବହାର ଉଦାହରଣ

`moon.pkg` ମଧ୍ୟରେ ପରିଚୟ କରନ୍ତୁ:

```moonbit
import {
  "anydb/api/captcha",
}
```

କ୍ୟାପଚା ସୃଷ୍ଟି, ପରସ୍ପର-କ୍ରିୟାଶୀଳ ସୂଚନା ରେଣ୍ଡର୍ କରି ଅସିଂକ୍ରୋନସ୍ ଭାବେ ପରିସ୍ଥାୟିତ କରନ୍ତୁ ଏବଂ ବ୍ୟବହାରକାରୀ କ୍ଲିକ୍ ପ୍ରମାଣୀକରଣ କରନ୍ତୁ:

```moonbit
// I/O ରହିତ ଶୂଦ୍ଧ ଫଳନ ପଦ୍ଧତି (ହଷ୍ଟ୍ ନିଜସ୍ୱ ଅସିଂକ୍ରୋନସ୍ ଷ୍ଟୋରେଜ୍ ନିୟନ୍ତ୍ରଣ କରିବାର ପରିସ୍ଥିତି ପାଇଁ ଉପଯୁକ୍ତ)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// ହଷ୍ଟ୍ ଅସିଂକ୍ରୋନସ୍ ଭାବେ ଷ୍ଟୋରେଜ୍‌ରେ ଲେଖେ ଓ ପ୍ରମାଣୀକରଣ ସମୟରେ seed କୁ ପରମାଣୁ-ମାଧ୍ୟମରେ ବିଲୋପ କରେ, ତାପରେ କ୍ଲିକ୍ ସ୍ଥାନାଙ୍କ ଯାଞ୍ଚ କରେ
@captcha.verify_clicks(cfg, salt, seed, clicks)

// ଅସିଂକ୍ରୋନସ୍ Store ପଦ୍ଧତି (କୋରୁଟାଇନ୍ ସସ୍ପେନ୍ସନ ମାଧ୍ୟମରେ ବ୍ୟାକେଣ୍ଡ ଷ୍ଟୋରେଜ୍ ପ୍ରବେଶ ସମର୍ଥିତ)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// ଚ୍ୟାଲେଞ୍ଜ ସୃଷ୍ଟି କରି ଅସିଂକ୍ରୋନସ୍ ଭାବେ store ରେ ଲେଖନ୍ତୁ (ttl_s~ ସେକେଣ୍ଡ-ସ୍ତରୀୟ ସମୟସୀମା ସହିତ)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips କ୍ରମାନ୍ୱୟ SVG ସୂଚନା ଚିତ୍ର, ch.rounds[0].webp ଡାଇନାମିକ୍ WebP ବାଇଟ୍ ଷ୍ଟ୍ରିମ୍

// ପ୍ରମାଣୀକରଣ ସମୟରେ ପରମାଣୁ del(seed) ସେବା-ପ୍ରୋକ୍ରିୟା, ପ୍ରମାଣ ପରେ seed କୁ ରଦ୍ଦ କରାଯାଏ
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

ସ୍ୱାଧୀନ ଫଳନ ମାଧ୍ୟମରେ ହିଟ୍ ଅଞ୍ଚଳ ନିର୍ଣ୍ଣୟ କିମ୍ବା ଏକ-ଚକ୍ର ଚ୍ୟାଲେଞ୍ଜ ସୃଷ୍ଟି କରନ୍ତୁ:

```moonbit
// କେବଳ ପ୍ରମାଣୀକରଣ ବିନ୍ଦୁ ନିର୍ଣ୍ଣୟ କରେ, ଚିତ୍ର ରେଣ୍ଡରିଂ କରେ ନାହିଁ
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// ନିର୍ଦ୍ଦିଷ୍ଟ ଚକ୍ରର ପରସ୍ପର-କ୍ରିୟାଶୀଳ ଗ୍ରାଫିକ୍ସ ଓ ଡାଇନାମିକ୍ WebP ସ୍ୱାଧୀନ ଭାବେ ରେଣ୍ଡର୍ କରେ
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## ଇଣ୍ଟରଫେସ ବର୍ଣ୍ଣନା

### ଅସିଂକ୍ରୋନସ୍ ଷ୍ଟୋରେଜ୍ ଚୁକ୍ତି

- `Store` କୋରୁଟାଇନ୍ ଅସିଂକ୍ରୋନସ୍ ଏକ-ପ୍ରୟୋଗ ଚ୍ୟାଲେଞ୍ଜ ଅବସ୍ଥା ଷ୍ଟୋରେଜ୍ ଟ୍ରେଇଟ୍, ଯାହା `async fn put(Self, Bytes, ttl_s~ : Int32)` (seed ଓ ସେକେଣ୍ଡ-ସ୍ତରୀୟ ସମୟସୀମା ଲେଖିବା) ଓ `async fn del(Self, Bytes) -> Bool` (ପରମାଣୁ ବିଲୋପ ଏବଂ seed ସଚଳ କି ନାହିଁ ସୂଚାଇଥାଏ) ଅନ୍ତର୍ଭୁକ୍ତ
- `MemStore(max_entries?, now_ms?)` : ମେମୋରୀ-ମ୍ୟାପଡ୍ `Store` ପ୍ରାମାଣିକ ଅବ୍ୟବସ୍ଥା, ସର୍ବାଧିକ ଧାରା ସୀମା ଓ ସ୍ୱ-ନିର୍ଦ୍ଧାରିତ ଘଣ୍ଟା-ପ୍ରତ୍ୟାବୃତ୍ତି ସମର୍ତ୍ଥନ କରେ

### ସୃଷ୍ଟି ଓ ପ୍ରମାଣୀକରଣ ପ୍ରବେଶ-ବିନ୍ଦୁ

- `Config` / `Config::default()`: କ୍ୟାନଭସ ଓସାର-ଉଚ୍ଚତା, ଏନକୋଡିଂ ଗୁଣବତ୍ତା, ସମୟସୀମା, ଚକ୍ର ସଂଖ୍ୟା ଓ ହିଟ୍ ସହନ-ମାପ ପରିବର୍ତ୍ତନ କରନ୍ତୁ
- `create_challenge(cfg, salt, seed)`: I/O ରହିତ ଶୂଦ୍ଧ ଫଳନ, ସମସ୍ତ ଚକ୍ର ସମ୍ବଳିତ `Challenge` ସୃଷ୍ଟି କରେ
- `verify_clicks(cfg, salt, seed, clicks)`: I/O ରହିତ ଶୂଦ୍ଧ ଫଳନ, ଶୂନ୍ୟ ଅତିରିକ୍ତ ବାଣ୍ଟନରେ କ୍ଲିକ୍ ସ୍ଥାନାଙ୍କ ଓ ବୃଣ୍ଟ ଅଞ୍ଚଳ ହିଟ୍ ଅବସ୍ଥା ପ୍ରମାଣୀକରଣ କରେ
- `Captcha(store, salt, config?)`: ଡିପ୍ଲଏମେଣ୍ଟ ସଲ୍ଟ ମୂଲ୍ୟ `salt`, ଆନୁମାନୀକ ଗଠନ `Config` ଓ ଷ୍ଟୋରେଜ୍ ବ୍ୟାକେଣ୍ଡ ବାନ୍ଧନ କରେ ଏବଂ ପାରାମିଟର ଯାଞ୍ଚ କରେ
- `Captcha::create_with_seed(seed)`: ଅସିଂକ୍ରୋନସ୍ ଭାବେ `Challenge` ସୃଷ୍ଟି କରି `put(seed, ttl_s~)` ମାଧ୍ୟମରେ `store` ରେ ଲେଖେ
- `Captcha::verify(seed, clicks)`: ପରମାଣୁ `del(seed)` ସେବା-କଲ୍ ପ୍ରୋକ୍ରିୟା କରେ ଏବଂ କ୍ଲିକ୍ ସ୍ଥାନାଙ୍କ ପ୍ରମାଣୀକରଣ କରେ
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: ନିର୍ଦ୍ଦିଷ୍ଟ ବିନ୍ୟାସ ଅଲଗୋରିଦମ ଅନୁସାରେ ସମସ୍ତ `Target` (ବୃଣ୍ଟ କେନ୍ଦ୍ର ଓ ହିଟ୍ ପରିବୃତ୍ତି) ପ୍ରତ୍ୟାହତ କରେ ଏବଂ ସ୍ଥାନାଙ୍କ ହିଟ୍ ହୁଏ କି ନାହିଁ ନିର୍ଣ୍ଣୟ କରେ
- `generate_round(cfg, salt, seed, round_idx)`: ଏକ-ଚକ୍ର `Round` ଚିତ୍ର ଓ SVG ସୂଚନା ସ୍ୱାଧୀନ ଭାବେ ରେଣ୍ଡର୍ କରେ

### ସ୍ଥିରାଙ୍କ ଓ ତ୍ରୁଟି

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: ସଲ୍ଟ ମୂଲ୍ୟ, seed, ନିର୍ଦ୍ଦିଷ୍ଟ ସମୟସୀମା, ନିର୍ଦ୍ଦିଷ୍ଟ ସର୍ବାଧିକ କେଶ seed ସଂଖ୍ୟା ଓ ସର୍ବାଧିକ ଚକ୍ର ସୀମା
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`, `message()` ପଦ୍ଧତି ପ୍ରଦାନ କରେ

## ସଂରଚନା ଡିଜାଇନ୍

- ନିର୍ଦ୍ଦିଷ୍ଟ କ୍ରୀଡାତ୍ମକ ଡିଏରିଭେସନ: [blake3](https://github.com/anydb-run/api/tree/main/blake3) ର `hash_uint64_block` ବ୍ୟବହାର କରି ସ୍କାଲାର୍ ରେଜିଷ୍ଟର ମଧ୍ୟରେ ଶୂନ୍ୟ ବାଣ୍ଟନରେ seed ଡିଏରିଭ୍ କରେ, `WyRand` ସହକାରରେ ବହୁ-ବ୍ୟାକେଣ୍ଡ ହିଟ୍ ସ୍ଥାନାଙ୍କ ସମାନତା ନିଶ୍ଚିତ କରେ
- ଆକାଶ-ଆଲୋକ ପୃଷ୍ଠଭୂମି ଓ କଣିକା ବ୍ୟାଟ୍ ପ୍ରୋସେସିଂ: କଣିକା ବିତରଣ ସ୍ୱରୂପ-ସେଟ୍ ଧାଡ଼ି ମାଧ୍ୟମରେ ସାଇନ୍-କୋସାଇନ୍ କୋଣ ଉପାଦାନ ପୂର୍ବ-ଗଣନା କରେ, Native ବ୍ୟାକେଣ୍ଡ C/SIMD ପ୍ରସାରଣ ମାଧ୍ୟମରେ ARM64 NEON ଓ x86_64 AVX2 ଆକାଶ-ଆଲୋକ ଅଙ୍କନ ଓ ଶାଖା-ରହିତ ଆଲୋକ-ଦାଗ ମିଶ୍ରଣ ତ୍ୱରଣ କରେ, ଅନ୍ୟ ବ୍ୟାକେଣ୍ଡଗୁଡ଼ିକ ସ୍କାଲାର୍ କିମ୍ବା SWAR ପାଥ୍ ଚାଳନା କରେ ଏବଂ ଏଣଭେଲୋପ୍ ବକ୍ସ ଅନୁସାରେ ଅଦୃଶ୍ୟ ପରିସର ବାଦ୍ ଦେଇଥାଏ

## ପ୍ରଦର୍ଶନ ପରୀକ୍ଷା

${ ./bench.md }

ମାନକ ପ୍ରୋଗ୍ରାମ ଓ ସମୟ-ବିଶ୍ଳେଷଣ ଗଠନ ପାଇଁ [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench) ଦେଖନ୍ତୁ।
