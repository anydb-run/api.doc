# captcha

ආලෝක-කණිකා ක්ලික්-තෝරාගැනීමේ සත්‍යාපන කේත නිර්මාණය සහ සත්‍යාපන පුස්තකාලයක්. Native, Wasm, Wasm-GC සහ JS ඉලක්ක සඳහා ද සහාය දක්වයි.

උත්සාහ රූපය ගතික WebP ඇනිමේෂන් ලෙස රේන්ඩර් කරයි. ඇතුළත [webp](https://github.com/anydb-run/api/tree/main/webp) මත රඳා පවතින හානිකාර ඇනිමේෂන් කේතනය සිදු කරන අතර, [blake3](https://github.com/anydb-run/api/tree/main/blake3) නියතිමය යතුරු ව්‍යුත්පන්නය සහ WyRand ව්‍යාජ-අහඹු ප්‍රවාහය මඟින් තත්ත්ව රහිත සම්බන්ධතා කලාප Rust ක්‍රියාන්විතයෙන් ඛණ්ඩාංක අනුව එකම බව සහතික කරයි.

## භාවිතා නිදර්ශන

`moon.pkg` තුළ ඇතුළත් කරන්න:

```moonbit
import {
  "anydb/api/captcha",
}
```

සත්‍යාපන කේතය නිර්මාණය කර, අන්තර්ක්‍රියාත්මක ඉඟි රේන්ඩර් කර, අසමකාලීනව පරිශීලක ක්ලික් ස්ථිරව ගබඩා කර සත්‍යාපනය කරන්න:

```moonbit
// I/O රහිත ශුද්ධ ශ්‍රිත ක්‍රමය (ප්‍රාග්‍රාහකයා අසමකාලීන ගබඩාව පාලනය කරන අවස්ථා සඳහා සුදුසුයි)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// ප්‍රාග්‍රාහකයා අසමකාලීනව ගබඩාවට ලියන අතර, සත්‍යාපනයේදී seed එක පරමාණුකව මකා, පසුව ක්ලික් ඛණ්ඩාංක සංසන්දනය කරයි
@captcha.verify_clicks(cfg, salt, seed, clicks)

// අසමකාලීන Store ක්‍රමය (කොරුටීන් නැවැත්වීම හරහා පසුපිට ගබඩාවකට සම්බන්ධ වීමට සහාය දක්වයි)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// උත්සාහය නිර්මාණය කර අසමකාලීනව store වෙත ලියන්න (ttl_s~ තත්පර මට්ටමේ කල්පැවැත්ම සමඟ)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips යනු ක්‍රමානුකූල SVG ඉඟි රූප වන අතර, ch.rounds[0].webp යනු ගතික WebP බයිට් ප්‍රවාහයයි

// සත්‍යාපනයේදී පරමාණුක del(seed) පරිභෝජනය ආරම්භ වන අතර, තහවුරු කළ පසු seed එක අවලංගු කරයි
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

ස්වාධීන ශ්‍රිත භාවිතයෙන් සම්බන්ධතා කලාප නිස්සාරණය කරන්න හෝ එක් වටයක උත්සාහය නිර්මාණය කරන්න:

```moonbit
// සත්‍යාපන ස්ථාන පමණක් නිස්සාරණය කරයි, රූප රේන්ඩර් කිරීම සිදු නොකරයි
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// අංකිත වටයේ අන්තර්ක්‍රියාත්මක රූප සහ ගතික WebP ස්වාධීනව රේන්ඩර් කරයි
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## අතුරුමුහුණත් විස්තර

### අසමකාලීන ගබඩා ගිවිසුම

- `Store`: කොරුටීන් අසමකාලීනව එක් වරක් උත්සාහ තත්ත්වය ගබඩා කරන ලක්ෂණයකි. `async fn put(Self, Bytes, ttl_s~ : Int32)` (seed සහ තත්පර මට්ටමේ කල්පැවැත්ම ලියන්න) සහ `async fn del(Self, Bytes) -> Bool` (පරමාණුකව මකා seed වලංගුද යන්න ආපසු දෙන්න) ඇතුළත් වේ
- `MemStore(max_entries?, now_ms?)`: මතක සිතියම් `Store` යොමු ක්‍රියාන්විතයක් වන අතර, උපරිම ඇතුළත් කිරීම් සීමාව සහ අභිරුචි කාලපාඨක කැඳවීම් සඳහා සහාය දක්වයි

### නිර්මාණය සහ සත්‍යාපන ප්‍රවේශ

- `Config` / `Config::default()`: කැන්වස් පළල-උස, කේතන ගුණාත්මකභාවය, කල්පැවැත්මේ කාලය, වට සංඛ්‍යාව සහ සම්බන්ධතා ඉඩකඩ සැකසීම්
- `create_challenge(cfg, salt, seed)`: I/O රහිත ශුද්ධ ශ්‍රිතයක්. සියලු වට ඇතුළත් `Challenge` එකක් නිර්මාණය කරයි
- `verify_clicks(cfg, salt, seed, clicks)`: I/O රහිත ශුද්ධ ශ්‍රිතයක්. අමතර වෙන්කිරීමක් නොමැතිව ක්ලික් ඛණ්ඩාංක සහ වෘත්ත කලාප සම්බන්ධතා තත්ත්වය සත්‍යාපනය කරයි
- `Captcha(store, salt, config?)`: ස්ථානගත සල්ට් `salt`, විකල්ප `Config` සහ ගබඩා පසුබිම බැඳීම සහ පරාමිති සත්‍යාපනය
- `Captcha::create_with_seed(seed)`: අසමකාලීනව `Challenge` එකක් නිර්මාණය කර `put(seed, ttl_s~)` මඟින් `store` වෙත ලියයි
- `Captcha::verify(seed, clicks)`: පරමාණුක `del(seed)` පරිභෝජන කැඳවීම ආරම්භ කර ක්ලික් ඛණ්ඩාංක සත්‍යාපනය කරයි
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: නියතිමය සැලසුම් ඇල්ගොරිතමය අනුව සියලු `Target` (කේන්ද්‍රය සහ සම්බන්ධතා අරය) ආපසු දෙන අතර, ඛණ්ඩාංකය සම්බන්ධතා කලාපය තුළ පවතීද යන්න තීරණය කරයි
- `generate_round(cfg, salt, seed, round_idx)`: එක් වටයක `Round` රූපය සහ SVG ඉඟි ස්වාධීනව රේන්ඩර් කරයි

### නියත සහ දෝෂ

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: සල්ට් දිග, seed දිග, ඩිෆෝල්ට් කල්පැවැත්ම, ඩිෆෝල්ට් උපරිම ගබඩා seed සංඛ්‍යාව සහ උපරිම වට සංඛ්‍යා සීමා
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)` ඇතුළත් වන අතර, `message()` ක්‍රමය සපයයි

## ගෘහ නිර්මාණය

- නියතිමය ක්‍රිප්ටෝග්‍රාෆික ව්‍යුත්පන්නය: [blake3](https://github.com/anydb-run/api/tree/main/blake3) හි `hash_uint64_block` භාවිතයෙන් ස්කේලර් රෙජිස්ටර් තුළ අමතර වෙන්කිරීමක් නොමැතිව seed ව්‍යුත්පන්න කරන අතර, `WyRand` සමඟ එක්ව පසුබිම් අතර සම්බන්ධතා ඛණ්ඩාංක එකම බව සහතික කරයි
- දිව්‍යාලෝක පසුබිම සහ කණිකා පරිභාෂණය: කණිකා ව්‍යාප්තිය සඳහා ව්‍යුහාත්මක ඇරේ භාවිතයෙන් sine/cosine කලාප පූර්ව-ගණනය කරයි. Native පසුබිම C/SIMD ප්‍රසාරණ මඟින් ARM64 NEON සහ x86_64 AVX2 දිව්‍යාලෝක අඳින්නේ සහ ශාඛා රහිත ආලෝක මිශ්‍රණය ත්වරණය කරයි. අනෙකුත් පසුබිම් ස්කේලර් හෝ SWAR මාර්ග භාවිතා කරන අතර, ඇසුරුම් පෙට්ටිය අනුව නොපෙනෙන ප්‍රදේශ ඉවත් කරයි

## කාර්යසාධන ඇගයීම

${ ./bench.md }

මූලික වැඩසටහන් සහ කාල විශ්ලේෂණ සැකසුම් [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench) හි දැක්වේ.
