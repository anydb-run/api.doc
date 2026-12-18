# captcha

Oqimli yorug'lik zarrachalari asosidagi bosish orqali tasdiqlash kodini yaratish va tekshirish kutubxonasi; Native, Wasm, Wasm-GC hamda JS maqsadlarini bir vaqtning o'zida qo'llab-quvvatlaydi.

Sinov tasviri dinamik WebP animatsiyasi sifatida renderlanadi. Ichki jarayonda [webp](https://github.com/anydb-run/api/tree/main/webp) vositasida yo'qotishli animatsiya kodlanadi, [blake3](https://github.com/anydb-run/api/tree/main/blake3) orqali deterministik kalit hosil qilinishi hamda WyRand soxta tasodifiy oqimi yordamida holatsiz zarba hududlari Rust implementatsiyasidagi koordinatalar bilan birma-bir mosligi ta'minlanadi.

## Ishlatish misoli

`moon.pkg` faylga kiritish:

```moonbit
import {
  "anydb/api/captcha",
}
```

Tasdiqlash kodini yaratish, interaktiv ko'rsatmalarni renderlash, foydalanuvchi bosishlarini asinxron ravishda saqlash va tekshirish:

```moonbit
// I/O ishlamaydigan sof funksiya usuli (host o'zi asinxron saqlashni boshqaradigan holatlar uchun mos)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Host asinxron ravishda saqlashga yozadi, tekshirish paytida seed'ni atomar o'chiradi va keyin bosilgan koordinatalarni tekshiradi
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Asinxron Store usuli (korutinalarni to'xtatib orqa saqlash tizimiga ulashni qo'llab-quvvatlaydi)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Sinovni yaratish va store'ga asinxron yozish (ttl_s~ soniyalik yaroqlilik muddati bilan)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips — tartiblangan SVG ko'rsatma grafiklari, ch.rounds[0].webp — dinamik WebP bayt oqimi

// Tekshirish paytida seed'ni iste'mol qilish uchun atomar del(seed) bajariladi, tekshiruvdan so'ng seed bekor qilinadi
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Zarba hududini alohida funksiya orqali aniqlash yoki bitta tur sinovini yaratish:

```moonbit
// Faqat tekshiruv nuqtalarini aniqlaydi, tasvirni renderlamaydi
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Belgilangan tur uchun interaktiv grafikalar va dinamik WebP'ni alohida renderlaydi
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Interfeys tavsifi

### Asinxron saqlash shartnomasi

- `Store`: korutinalar orqali asinxron, bir martalik sinov holatini saqlash xususiyati. `async fn put(Self, Bytes, ttl_s~ : Int32)` (seed'ni va soniyalik yaroqlilik muddatini yozish) hamda `async fn del(Self, Bytes) -> Bool` (seed'ni atomar o'chirib, uning amaldaligi haqida javob qaytarish) metodlarini o'z ichiga oladi.
- `MemStore(max_entries?, now_ms?)`: xotiraga aks ettirilgan `Store` referens-implementatsiyasi; maksimal elementlar soni va maxsus soat callback'ini qo'llab-quvvatlaydi.

### Yaratish va tekshirish kirish nuqtalari

- `Config` / `Config::default()`: kanvas kengligi va balandligi, kodlash sifati, yaroqlilik muddati, turlar soni hamda zarba toleransini sozlaydi.
- `create_challenge(cfg, salt, seed)`: I/O ishlamaydigan sof funksiya; barcha turlarni o'z ichiga olgan `Challenge`'ni yaratadi.
- `verify_clicks(cfg, salt, seed, clicks)`: I/O ishlamaydigan sof funksiya; qo'shimcha alokatsiyasiz bosilgan koordinatalar va doiraviy zarba holatlarini tekshiradi.
- `Captcha(store, salt, config?)`: `salt` deploy salt qiymati, ixtiyoriy `Config` konfiguratsiyasi va saqlash backend'ini bog'lab, parametrlarni tekshiradi.
- `Captcha::create_with_seed(seed)`: asinxron ravishda `Challenge` yaratadi va uni `put(seed, ttl_s~)` orqali `store`'ga yozadi.
- `Captcha::verify(seed, clicks)`: seed'ni iste'mol qilish uchun atomar `del(seed)` chaqiruvini boshlab, bosilgan koordinatalarni tekshiradi.
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: deterministik joylashtirish algoritmi asosida barcha `Target`'larni (markaz va zarba radiusi) qaytaradi hamda koordinata zarba hududiga tushishini aniqlaydi.
- `generate_round(cfg, salt, seed, round_idx)`: bitta tur `Round` tasviri va SVG ko'rsatmasini alohida renderlaydi.

### Konstantalar va xatolar

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: salt va seed uzunligi, standart yaroqlilik muddati, standart maksimal keshlanadigan seedlar soni hamda maksimal tur soni chegaralari.
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)` xatolarini o'z ichiga oladi va `message()` metodini taqdim etadi.

## Arxitektura dizayni

- Deterministik kriptografik kalit hosil qilish: [blake3](https://github.com/anydb-run/api/tree/main/blake3) ning `hash_uint64_block` funksiyasidan foydalanib, skalyar registerlarda qo'shimcha alokatsiyasiz seed hosil qilinadi; `WyRand` bilan birgalikda turli backend'larda zarba koordinatalarining bir xilligi ta'minlanadi.
- Osmon yorug'ligi foni va zarrachalarni partiyaviy qayta ishlash: zarrachalar taqsimoti uchun sinus va kosinus fazaviy komponentlari struktura massivlari ko'rinishida oldindan hisoblanadi. Native backend'ida C/SIMD kengaytmalari orqali ARM64 NEON va x86_64 AVX2 platformalarida osmon yorug'ligini chizish hamda shoxsiz yorug'lik dog'larini aralashtirish tezlashtiriladi; qolgan backend'larda skalyar yoki SWAR yo'llari ishlatilib, qalqib chiqish qutisi asosida ko'rinmaydigan sohalar chiqarib tashlanadi.

## Unumdorlik baholashi

${ ./bench.md }

Benchmark dasturi va vaqt tahlili konfiguratsiyasi [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench) da ko'rsatilgan.
