# captcha

የብርሃን ቅንጣቶችን በመጫን የሚሠራ የማረጋገጫ ኮድ ማመንጫና ማረጋገጫ ላይብረሪ፤ Native፣ Wasm፣ Wasm-GC እና JS ዒላማዎችን በአንድ ጊዜ ይደግፋል።

የፈተና ምስሉ እንደ ተንቀሳቃሽ WebP አኒሜሽን ይቀርጻል፤ ውስጣዊ ሥራው [webp](https://github.com/anydb-run/api/tree/main/webp) ላይ በመመርኮዝ ጉዳት ያለውን የአኒሜሽን ኢንኮዲንግ ለማከናወን ነው፤ በተጨማሪም በ[blake3](https://github.com/anydb-run/api/tree/main/blake3) ውሳኔያዊ የቁልፍ ማውጣት እና WyRand ሐሰተኛ የዘፈቀደ ፍሰት በመጠቀም፣ ሁኔታ-አልባ የመድረሻ ክልሎች ከRust ማኔጅመንት ጋር በየኮኦርዲኔቱ እንዲመሳሰሉ ያረጋግጣል።

## የአጠቃቀም ምሳሌ

በ`moon.pkg` ውስጥ ያስገቡ፦

```moonbit
import {
  "anydb/api/captcha",
}
```

የማረጋገጫ ኮዱን ይፍጠሩ፣ የመስተጋብር መመሪያዎቹን ይቀርጹ፣ በአሲንክሮኒስ ሁኔታ ይቀምሱ እና የተጠቃሚውን ጠቅ ያረጋግጡ፦

```moonbit
// I/O የሌለው ንጹሕ ፈንክሽን ዘዴ (ማስተናገዱ በራሱ አሲንክሮኒስ ማከማቻን በሚቆጣጠርበት ሁኔታ ለሚስማማ)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// ማስተናገዱ በአሲንክሮኒስ ሁኔታ ወደ ማከማቻ ይጽፋል፤ በማረጋገጫ ጊዜም seedን በአቶሚክ ሁኔታ ያስወግዳል፣ ከዚያም የጠቅ ኮኦርዲኔቶቹን ይመረምራል
@captcha.verify_clicks(cfg, salt, seed, clicks)

// አሲንክሮኒስ Store ዘዴ (ኮሪቲንን በማቁረጥ ወደ ጀርባ ማከማቻ ለመገናኘት ይደግፋል)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// ፈተናውን ይፍጠሩ እና በአሲንክሮኒስ ሁኔታ ወደ store ይጽፉ (ttl_s~ በሰከንድ የሚቆጠር የመጠለያ ጊዜ አለው)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips የተደራጀ SVG መመሪያ ምስል ነው፣ ch.rounds[0].webp ደግሞ ተንቀሳቃሽ WebP ባይት ፍሰት ነው

// በማረጋገጫ ጊዜ atomic del(seed) ምግባርን ያነሳሳል፤ ከተረጋገጠ በኋላ seedን ይሰረዛል
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

የመድረሻ ክልሉን ለማውጣት ወይም የአንድ ዙር ፈተናን ለመፍጠር ለነጻ ፈንክሽኖች ይጠቀሙ፦

```moonbit
// የማረጋገጫ ነጥቦቹን ብቻ ያውጣል፣ ምስልን አይቀርጽም
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// የተወሰነውን ዙር መስተጋብራዊ ምስል እና ተንቀሳቃሽ WebP በተናጠል ይቀርጻል
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## የኢንተርፌስ ማብራሪያ

### የአሲንክሮኒስ ማከማቻ ውሎች

- `Store`፦ በኮሪቲን አሲንክሮኒስ ሁኔታ ለአንድ ጊዜ የሚቀር የፈተና ሁኔታ ማከማቻ ባህሪ፤ `async fn put(Self, Bytes, ttl_s~ : Int32)` (seedን እና በሰከንድ የሚቆጠር የመጠለያ ጊዜን የሚጽፍ) እና `async fn del(Self, Bytes) -> Bool` (በአቶሚክ ሁኔታ የሚያስወግድ እና seedው ተግባራዊ ነበር ወይስ አልነበረም የሚመልስ) ያካትታል።
- `MemStore(max_entries?, now_ms?)`፦ በማህደረ ትውስታ የተገጠመ የ`Store` ማጣቀሻ ትግበራ፤ ከፍተኛ የእቃዎች ወሰን እና የጊዜ መመለሻን ለመላመድ ይደግፋል።

### የማመንጫና የማረጋገጫ መግቢያዎች

- `Config` / `Config::default()`፦ የካንቨስ ስፋትና ከፍታ፣ የኢንኮዲንግ ጥራት፣ የመጠለያ ጊዜ፣ የዙሮች ብዛት እና የመድረሻ ተቻቻሊነትን የሚቆጣጠሩት ኮንፊገሬሽኖች።
- `create_challenge(cfg, salt, seed)`፦ I/O የሌለው ንጹሕ ፈንክሽን፤ ሁሉንም ዙሮች የያዘ `Challenge` ይፈጥራል።
- `verify_clicks(cfg, salt, seed, clicks)`፦ I/O የሌለው ንጹሕ ፈንክሽን፤ ተጨማሪ ማከማቻ ሳይፈጥር የጠቅ ኮኦርዲኔቶቹን እና ከክብ ክልሎች ጋር የመድረሻ ሁኔታቸውን ያረጋግጣል።
- `Captcha(store, salt, config?)`፦ የተዋወቀውን የዘር `salt`፣ አማራጭ `Config` እና የማከማቻ ጀርባ ጋር የሚያያዝ እና ፓራሜትሮቹን የሚያረጋግጥ ነው።
- `Captcha::create_with_seed(seed)`፦ በአሲንክሮኒስ ሁኔታ `Challenge` ይፈጥራል፣ ከዚያም `put(seed, ttl_s~)` በመጠቀም ወደ `store` ይጽፈዋል።
- `Captcha::verify(seed, clicks)`፦ atomic `del(seed)` ምግባርን ያነሳሳል እና የጠቅ ኮኦርዲኔቶቹን ያረጋግጣል።
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`፦ በውሳኔያዊ የስርዓተ ቆጠራ አልጎሪዝም መሠረት ሁሉንም `Target` (የክብ ማዕከል እና የመድረሻ ራዲየስ) ይመልሳል፤ ኮኦርዲኔቱ ውስጥ መድረሱንም ይወስናል።
- `generate_round(cfg, salt, seed, round_idx)`፦ የአንድ ዙር `Round` ምስልን እና SVG መመሪያን በተናጠል ይቀርጻል።

### ቋሚዎችና ስህተቶች

- `SALT_LEN`፣ `SEED_LEN`፣ `DEFAULT_TTL_S`፣ `DEFAULT_MAX_SEEDS`፣ `MAX_ROUND`፦ የsalt መጠን፣ የseed መጠን፣ የመነሻ የመጠለያ ጊዜ፣ የመነሻ ከፍተኛ የሚቀመጡ seedዎች ብዛት እና የከፍተኛ ዙሮች ወሰን።
- `CaptchaError`፦ `InvalidConfig`፣ `InvalidRound`፣ `InvalidLength`፣ `VerifyFail`፣ `Expired`፣ `WebpEncode`፣ `StoreError(String)`፤ `message()` ሜቶድ አለው።

## የአርክቴክቸር ንድፍ

- ውሳኔያዊ የክሕሊና ሥርዓት ማውጣት፦ [blake3](https://github.com/anydb-run/api/tree/main/blake3) የ`hash_uint64_block`ን በመጠቀም በስኬላር ሬጂስተሮች ውስጥ seedን ያለ ተጨማሪ ማከማቻ ያውጣል፤ `WyRand`ን ከማጣመር የተለያዩ ጀርባዎችን በማቋረጥ የመድረሻ ኮኦርዲኔቶችን እንዲመሳሰሉ ያረጋግጣል።
- የሰማይ ብርሃን ዳራ እና የቅንጣቶች ባች ማቀናበር፦ የቅንጣቶች ስርጭት የተዘጋጀ የመዋቅር ስብስብን በመጠቀም የሲን እና ኮሳይን ፌዝ ክፍሎችን ከወዲሁ ያስላል፤ Native ጀርባው C/SIMD መስፋፊያዎችን በመጠቀም በARM64 NEON እና x86_64 AVX2 ላይ የሰማይ ብርሃንን የመሳል ሥራን እና ያለ ቅርንጫፍ የብርሃን ነጥቦችን የመደባደብ ሥራን ያፋጥናል፤ ሌሎቹ ጀርባዎች ደግሞ ስኬላር ወይም SWAR መንገዶችን ይሠራሉ፣ እንዲሁም በአካባቢ ሳጥኖች ውስጥ ያልሚታዩ ክልሎችን ያስወግዳሉ።

## የአፈጻጸም ግምገማ

${ ./bench.md }

የመደበኛ ፈተና ፕሮግራሞቹና የጊዜ ትንተና ኮንፊገሬሽኖችን [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench) ውስጥ ይገኛሉ።
