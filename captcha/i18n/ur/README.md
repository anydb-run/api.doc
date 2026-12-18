# captcha

روشنی کے ذرات پر مبنی کلک کیپچا تیار کرنے اور تصدیق کرنے والی لائبریری، جو Native، Wasm، Wasm-GC اور JS اہداف کو یکساں طور پر سپورٹ کرتی ہے۔

چیلنج کی تصویر کو متحرک WebP اینیمیشن کے طور پر رینڈر کیا جاتا ہے، اندرونی طور پر نقصان دہ اینیمیشن انکوڈنگ کے لیے [webp](https://github.com/anydb-run/api/tree/main/webp) پر انحصار کرتی ہے، اور [blake3](https://github.com/anydb-run/api/tree/main/blake3) کے ذریعے تعیّن کلید اخذ اور WyRand جعلی اتفاقی اسٹریم کے ذریعے بے حالت میچنگ علاقوں کی Rust نفاذ سے ہر کوآرڈینیٹ پر مطابقت یقینی بنائی جاتی ہے۔

## استعمال کی مثال

`moon.pkg` میں شامل کریں:

```moonbit
import {
  "anydb/api/captcha",
}
```

کیپچا تیار کریں، تعاملی رہنماؤں کو رینڈر کریں، اور صارف کے کلک کو غیر متزامن طور پر مستقل ذخیرہ کرکے تصدیق کریں:

```moonbit
// بآئی او خالص فنکشن طریقہ (ان حالات کے لیے موزوں جہاں میزبان خود غیر متزامن ذخیرہ کاری کو کنٹرول کرے)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// میزبان غیر متزامن طور پر ذخیرے میں لکھے، تصدیق کے وقت seed کو ایٹمی طور پر حذف کرے، پھر کلک کے کوآرڈینیٹس کا موازنہ کرے
@captcha.verify_clicks(cfg, salt, seed, clicks)

// غیر متزامن Store طریقہ (کورٹینز کو روک کر بیک اینڈ ذخیرے سے منسلک کرنے کی سہولت)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// چیلنج تیار کریں اور اسے غیر متزامن طور پر store میں لکھیں (ttl_s~ سیکنڈ پیمانے کی میعادِ ختمی کے ساتھ)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips ترتیب یافتہ SVG رہنما شکلیں ہیں، جبکہ ch.rounds[0].webp متحرک WebP بائٹ اسٹریم ہے

// تصدیق کے وقت ایٹمی del(seed) استعمال کو متحرک کیا جاتا ہے، اور تصدیق کے بعد seed منسوخ کر دیا جاتا ہے
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

مکمل علاقہ اخذ کرنے یا ایک راونڈ کا چیلنج تیار کرنے کے لیے الگ فنکشنز استعمال کریں:

```moonbit
// صرف تصدیقی پوائنٹس اخذ کریں، تصویر رینڈر نہ کریں
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// مخصوص راونڈ کے تعاملی گرافکس اور متحرک WebP کو الگ سے رینڈر کریں
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## انٹرفیس کی وضاحت

### غیر متزامن ذخیرہ کاری معاہدہ

- `Store`: کورٹینز کے ذریعے غیر متزامن طور پر ایک بار چیلنج کی حالت محفوظ کرنے کی خصوصیت، جس میں `async fn put(Self, Bytes, ttl_s~ : Int32)` (seed اور سیکنڈ پیمانے کی میعادِ ختمی لکھنا) اور `async fn del(Self, Bytes) -> Bool` (seed کو ایٹمی طور پر حذف کرکے اس کی مؤثریت کی اطلاع دینا) شامل ہیں
- `MemStore(max_entries?, now_ms?)`: میموری میپ شدہ `Store` کا حوالہ نفاذ، جو زیادہ سے زیادہ اندراجات کی حد اور حسبِ ضرورت کلک بیک اِن کو سپورٹ کرتا ہے

### تیار اور تصدیق کے نقطۂ آغاز

- `Config` / `Config::default()`: کینوس کی چوڑائی اور اونچائی، انکوڈنگ معیار، میعادِ ختمی، راونڈز کی تعداد اور میچنگ رواداری کی ترتیب دیتا ہے
- `create_challenge(cfg, salt, seed)`: بآئی او خالص فنکشن، جو تمام راونڈز پر مشتمل `Challenge` تیار کرتا ہے
- `verify_clicks(cfg, salt, seed, clicks)`: بآئی او خالص فنکشن، جو بغیر کسی اضافی الاٹمنٹ کے کلک کوآرڈینیٹس اور دائرہ نما علاقے میں میچنگ کی حالت کی تصدیق کرتا ہے
- `Captcha(store, salt, config?)`: تعیناتی سالٹ `salt`، اختیاری ترتیب `Config` اور ذخیرہ کاری بیک اینڈ کو منسلک کرتا ہے اور پیرامیٹرز کی تصدیق کرتا ہے
- `Captcha::create_with_seed(seed)`: غیر متزامن طور پر `Challenge` تیار کرتا ہے اور اسے `put(seed, ttl_s~)` کے ذریعے `store` میں لکھتا ہے
- `Captcha::verify(seed, clicks)`: ایٹمی `del(seed)` استعمال کو متحرک کرتا ہے اور کلک کوآرڈینیٹس کی تصدیق کرتا ہے
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: تعیّن ترتیبی الگورتھم کے مطابق تمام `Target` (مرکزی نقطے اور میچنگ نصف قطر) واپس کرتا ہے اور یہ طے کرتا ہے کہ کوآرڈینیٹ میچنگ علاقے میں ہے یا نہیں
- `generate_round(cfg, salt, seed, round_idx)`: ایک راونڈ کی `Round` تصویر اور SVG رہنما کو الگ سے رینڈر کرتا ہے

### مستقلات اور خطاؤں

- `SALT_LEN`، `SEED_LEN`، `DEFAULT_TTL_S`، `DEFAULT_MAX_SEEDS`، `MAX_ROUND`: سالٹ، seed، طے شدہ مؤثر مدت، طے شدہ زیادہ سے زیادہ کیش شدہ seed کی تعداد اور راونڈز کی زیادہ سے زیادہ تعداد کی حدود
- `CaptchaError`: `InvalidConfig`، `InvalidRound`، `InvalidLength`، `VerifyFail`، `Expired`، `WebpEncode`، `StoreError(String)`، جو `message()` طریقہ فراہم کرتا ہے

## فن تعمیر کا ڈیزائن

- تعیّن کریپٹوگرافیک اخذ: [blake3](https://github.com/anydb-run/api/tree/main/blake3) کے `hash_uint64_block` کو استعمال کرتے ہوئے اسکیلر رجسٹروں میں صفر الاٹمنٹ کے ساتھ seed اخذ کیا جاتا ہے، جبکہ `WyRand` کے ساتھ مل کر مختلف بیک اینڈز پر میچنگ کوآرڈینیٹس کی مطابقت یقینی بنائی جاتی ہے
- آسمانی روشنی کا پس منظر اور ذرات کا بچھ پروسیسنگ: ذرات کی تقسیم کے لیے اسٹرکچر کے اَریے میں ساائن اور کو ساائن فیز اجزا کو پہلے سے شمار کیا جاتا ہے۔ Native بیک اینڈ C/SIMD توسیعات کے ذریعے ARM64 NEON اور x86_64 AVX2 پر آسمانی روشنی کی ڈرائنگ اور بغیر شاخ والے روشنی کے دھبوں کے الیاسنگ کو تیز کرتا ہے؛ باقی بیک اینڈز اسکیلر یا SWAR راستے چلاتے ہیں اور انولوپ باکس کے مطابق غیر نظر آنے والے حصوں کو خارج کرتے ہیں

## کارکردگی کا جائزہ

${ ./bench.md }

بنچ مارک پروگرام اور وقت کی تفصیلی جانچ کی ترتیب [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench) میں موجود ہے۔
