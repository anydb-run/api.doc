# captcha

İşıq zərrəcikləri üzrə klik seçmə doğrulama kodu yaradma və yoxlama kitabxanası; Native, Wasm, Wasm-GC və JS hədəflərini dəstəkləyir.

Çətinlik təsviri dinamik WebP animasiyası kimi render edilir. Daxili olaraq [webp](https://github.com/anydb-run/api/tree/main/webp) vasitəsilə itkili animasiya kodlaşdırması həyata keçirilir, [blake3](https://github.com/anydb-run/api/tree/main/blake3) vasitəsilə deterministik açar törətməsi və WyRand psevdotəsadüfi axını ilə vəziyyətsiz uyğunluq sahələrinin Rust implementasiyasındakı koordinatlarla ardıcıllığı təmin olunur.

## İstifadə nümunəsi

`moon.pkg` faylına daxil edin:

```moonbit
import {
  "anydb/api/captcha",
}
```

Doğrulama kodu yaradın, qarşılıqlı təlimatları render edin və istifadəçi kliklərini asinkron şəkildə sabitləşdirib yoxlayın:

```moonbit
// I/O-suz saf funksiya üsulu (hostun özü asinkron yaddaşı idarə etdiyi hallar üçün uyğundur)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Host məlumatları asinkron şəkildə yaddaşa yazır, yoxlama zamanı seed-i atomar şəkildə silir və klik koordinatlarını yoxlayır
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Asinkron Store üsulu (korutinaların arxa plan yaddaşına bağlanmasını dəstəkləyir)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Çətinlik yaradır və onu asinkron şəkildə store-a yazır (ttl_s~ saniyəlik bitmə müddəti ilə)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips — ardıcıllıqla düzülmüş SVG təlimat qrafikası, ch.rounds[0].webp — dinamik WebP bayt axınıdır

// Yoxlama zamanı atomar del(seed) istehlakı baş verir və doğrulamadan sonra seed ləğv edilir
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Uyğunluq sahəsini müstəqil funksiya ilə müəyyənləşdirin və ya tək tur çətinliyi yaradın:

```moonbit
// Yalnız yoxlama nöqtələrini müəyyənləşdirir, təsvir render etmir
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Müəyyən edilmiş turun qarşılıqlı qrafikasını və dinamik WebP-ni müstəqil şəkildə render edir
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Arayüz izahı

### Asinkron yaddaş müqaviləsi

- `Store`: korutinaların asinkron şəkildə bir dəfəlik çətinlik vəziyyətini saxlayan xüsusiyyət; `async fn put(Self, Bytes, ttl_s~ : Int32)` (seed-i və saniyəlik bitmə müddətini yazır) və `async fn del(Self, Bytes) -> Bool` (seed-i atomar şəkildə silir və onun etibarlı olub-olmadığını qaytarır)
- `MemStore(max_entries?, now_ms?)`: yaddaş xəritəli `Store` istinad implementasiyası; maksimum element sayını və fərdi saat geri çağırmasını dəstəkləyir

### Yaradılma və yoxlama giriş nöqtələri

- `Config` / `Config::default()`: kətanın eni və hündürlüyünü, kodlaşdırma keyfiyyətini, bitmə müddətini, tur sayını və uyğunluq toleransını konfiqurasiya edir
- `create_challenge(cfg, salt, seed)`: I/O-suz saf funksiya; bütün turları əhatə edən `Challenge` yaradır
- `verify_clicks(cfg, salt, seed, clicks)`: I/O-suz saf funksiya; əlavə ayırma aparmadan klik koordinatlarını və dairəvi sahələrə uyğunluq vəziyyətini yoxlayır
- `Captcha(store, salt, config?)`: `salt` tətbiq duzunu, isteğe bağlı `Config` konfiqurasiyasını və yaddaş arxa planını bağlayır, parametrləri yoxlayır
- `Captcha::create_with_seed(seed)`: asinkron şəkildə `Challenge` yaradır və onu `put(seed, ttl_s~)` vasitəsilə `store`-a yazır
- `Captcha::verify(seed, clicks)`: atomar `del(seed)` istehlak çağırışını işə salır və klik koordinatlarını yoxlayır
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: deterministik yerləşdirmə alqoritminə əsasən bütün `Target` obyektlərini (mərkəz və uyğunluq radiusu) qaytarır və koordinatın uyğun gəlib-gəlmədiyini müəyyənləşdirir
- `generate_round(cfg, salt, seed, round_idx)`: tək turun `Round` təsvirini və SVG təlimatını müstəqil şəkildə render edir

### Sabitlər və xəralar

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: duz uzunluğu, seed uzunluğu, standart bitmə müddəti, standart maksimum saxlanılan seed sayı və maksimum tur sayı məhdudiyyətləri
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)` xəralarını ehtiva edir və `message()` metodunu təqdim edir

## Arxitektura dizaynı

- Deterministik kriptoqrafik törətmə: [blake3](https://github.com/anydb-run/api/tree/main/blake3) kitabxanasının `hash_uint64_block` funksiyasından istifadə edərək skalyar qeydlərdə sıfır ayırma ilə seed törədir və `WyRand` ilə arxa planlar arası uyğunluq koordinatlarının ardıcıllığını təmin edir
- Günəş işığı fonu və zərrəcik part-beynəlmiləşdirməsi: zərrəciklərin paylanması üçün struktur massivlərində sinüs və kosinus faz komponentləri əvvəlcədən hesablanır. Native arxa planı C/SIMD genişləndirmələri vasitəsilə ARM64 NEON və x86_64 AVX2 platformalarında günəş işığı rəsmçiliyini və budaqsız işıq ləkələrinin qarışdırılmasını sürətləndirir; digər arxa planlar isə skalyar və ya SWAR yolları ilə işləyir və sarmal qutulara əsasən görünməyən sahələri kənarlaşdırır

## Performans qiymətləndirməsi

${ ./bench.md }

Standart test proqramı və icra müddətinin təhlil konfiqurasiyası [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench) qovluğunda yerləşir.
