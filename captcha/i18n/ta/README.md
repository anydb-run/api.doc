# captcha

ஒளிப்படிமக் கணிகளைத் தேர்ந்தெடுத்து சரிபார்ப்புக் குறியீடுகளை உருவாக்கிச் சரிபார்க்கும் நூலகம்; Native, Wasm, Wasm-GC மற்றும் JS இலக்குகளையும் ஆதரிக்கிறது.

சவால் படத்தை இயக்கமுள்ள WebP அனிமேஷனாக வரையறுக்கிறது. இது இழப்புடைய அனிமேஷன் குறியாக்கத்திற்காக [webp](https://github.com/anydb-run/api/tree/main/webp) மீது உள்ளூராகச் சார்ந்திருக்கிறது; மேலும் [blake3](https://github.com/anydb-run/api/tree/main/blake3) மூலம் நிர்ணயமுறை சாவி உருவாக்கம் மற்றும் WyRand போலி-யாதுச்செயல் ஓட்டம் ஆகியவற்றின் மூலம், நிலையற்ற மோதல் பகுதிகள் Rust செயல்பாட்டின் ஒவ்வொரு ஆயத்துடனும் ஒத்திருப்பதை உறுதிப்படுத்துகிறது.

## பயன்பாட்டு எடுத்துக்காட்டு

`moon.pkg` இல் இவ்வாறு இணைக்கவும்:

```moonbit
import {
  "anydb/api/captcha",
}
```

சரிபார்ப்புக் குறியீட்டை உருவாக்கி, இடைமுக வழிகாட்டுதல்களை வரைந்து, பயனர் கிளிக்கை இணைநேரத்தில் நிலைப்படுத்திச் சரிபார்க்கவும்:

```moonbit
// I/O இல்லாத தூய சார்பு முறை (இணைநேர சேமிப்பை இயல்புரு மேலாண்மை செய்யும் சூழல்களுக்கு ஏற்றது)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// இயல்புரு இணைநேரத்தில் சேமிப்பகத்தில் எழுதி, சரிபார்ப்பின்போது seed-ஐ அணுமட்டத்தில் நீக்கி, பின்னர் கிளிக் ஆயங்களை ஒப்பிடும்
@captcha.verify_clicks(cfg, salt, seed, clicks)

// இணைநேர Store முறை (கொரூட்டின்களை நிறுத்திப் பின்னங்காட்சி சேமிப்பகத்துடன் இணைக்க ஆத
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// சவாலை உருவாக்கி store-இல் async முறையில் எழுதுகிறது (ttl_s~ வினாடி அளவீட்டு காலாவதி நேரத்துடன்)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips என்பது வரிசைப்படுத்தப்பட்ட SVG குறிப்பு வடிவங்கள், ch.rounds[0].webp என்பது dynamic WebP பைட் ஸ்ட்ரீம்

// சரிபார்ப்பு நேரத்தில் atomic del(seed) consumption-ஐ தூண்டுகிறது, சரிபார்த்த பின்னர் seed-ஐ ரத்துசெய்கிறது
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

தனி நேரியல்களைப் பயன்படுத்தி hit zones-ஐக் கணக்கிட அல்லது ஒற்றைச் சுற்றின் சவாலை உருவாக்க:

```moonbit
// சரிபார்ப்புப் புள்ளிகளை மட்டுமே கணக்கிடுகிறது, image rendering-ஐ நிரூபிக்காது
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// குறிப்பிட்ட சுற்றின் interactive வடிவங்களையும் dynamic WebP-யையும் தனியாக render செய்கிறது
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## இடைமுக விளக்கம்

### async சேமிப்பு ஒப்பந்தம்

- `Store` : coroutine-based async one-time சவால் நிலை சேமிப்பு trait, `async fn put(Self, Bytes, ttl_s~ : Int32)` (seed-ஐ வினாடி அளவீட்டு காலாவதி நேரத்துடன் எழுதுகிறது) மற்றும் `async fn del(Self, Bytes) -> Bool` (atomically நீக்குகிறது மற்றும் seed சரியானதா என்பதைத் திருப்புகிறது)
- `MemStore(max_entries?, now_ms?)` : memory-mapped `Store` reference implementation, maximum entry limit மற்றும் custom clock callback-ஐ ஆதரிக்கிறது

### உருவாக்கல் மற்றும் சரிபார்ப்பு நுழைவாயில்

- `Config` / `Config::default()` : canvas அகலம்/உயரம், encoding தரம், காலாவதி நேரம், சுற்று எண் மற்றும் hit tolerance-ஐ வடிவமைக்க
- `create_challenge(cfg, salt, seed)` : I/O இல்லாத pure function, அனைத்து சுற்றுகளையும் உள்ளடக்கிய `Challenge`-ஐ உருவாக்குகிறது
- `verify_clicks(cfg, salt, seed, clicks)` : I/O இல்லாத pure function, zero additional allocation மூலம் click coordinates மற்றும் circle hit நிலையைச் சரிபார்க்கிறது
- `Captcha(store, salt, config?)` : deployment salt value `salt`, optional `Config` மற்றும் storage backend-ஐ இணைத்து parameters-ஐச் சரிபார்க்கிறது
- `Captcha::create_with_seed(seed)` : async முறையில் `Challenge`-ஐ உருவாக்கி `put(seed, ttl_s~)` மூலம் `store`-இல் எழுதுகிறது
- `Captcha::verify(seed, clicks)` : atomic `del(seed)` consumption call-ஐத் தூண்டி click coordinates-ஐச் சரிபார்க்கிறது
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)` : deterministic layout algorithm மூலம் அனைத்து `Target`-களையும் (circle center மற்றும் hit radius) திருப்பி வழங்கி, coordinates hit ஆகியுள்ளனவா என்பதைத் தீர்மானிக்கிறது
- `generate_round(cfg, salt, seed, round_idx)` : ஒற்றை `Round` image மற்றும் SVG hint-ஐ தனியாக render செய்கிறது

### மாறிலிகள் மற்றும் பிழைகள்

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND` : salt, seed, default validity period, default maximum cached seeds மற்றும் maximum rounds constraints
- `CaptchaError` : `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`, `message()` முறையை வழங்குகிறது

## கட்டமைப்பு வடிவமைப்பு

- Deterministic cryptographic derivation: [blake3](https://github.com/anydb-run/api/tree/main/blake3)-இன் `hash_uint64_block`-ஐ scalar registers-இல் zero allocation seed derivation-க்குப் பயன்படுத்துகிறது, `WyRand`-உடன் cross-backend hit coordinate consistency-ஐ உறுதிப்படுத்துகிறது
- Sky light background மற்றும் particle batch processing: Particle distribution struct array-ல் precomputed sine/cosine phase components-ஐப் பயன்படுத்துகிறது, Native backend C/SIMD extensions மூலம் ARM64 NEON மற்றும் x86_64 AVX2 sky light rendering மற்றும் branchless light spot aliasing-ஐ மேம்படுத்துகிறது, மற்ற backends scalar அல்லது SWAR path-ஐ இயக்கி bounding box மூலம் invisible ranges-ஐ நீக்குகிறது

## செயல்திறன் மதிப்பீடு

${ ./bench.md }

Benchmark program மற்றும் time profiling configuration ஆகியவற்றை [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench)-இல் காணலாம்.
