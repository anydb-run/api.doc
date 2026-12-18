# hix/captcha

`hix` RPC serveri uchun bosish orqali tasdiqlash kodi vosita qatlami va chiziqli protokol kapsulasi.

HTTP yo'nalish vosita qatlami ulagach, `POST /captcha` orqali masalalarni avtomatik yuboradi; RPC ishlov berish funksiyasi `extract_captcha` ni chaqirganda, to'plam so'rovlarning k

Pastki darajadagi zarrachali tasdiqlash kodlash dvigateli [captcha](https://github.com/anydb-run/api/tree/main/captcha) da ko'rsatilgan; Valkey/Redis asosidagi holatsiz urug' saqlash tizimi esa [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) da joylashgan.

## Ishlatish namunasidan

`moon.pkg` ga kiritish:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Tasdiqlash kodlash vositasi ni ulash va himoyalangan RPC nuqta larida tekshiruvni ajratib olish:

```moonbit
// Pastki darajadagi tasdiqlash kodlash instansini boshlab, vositani ulash (standart ravishda POST /captcha ni tinglaydi)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Inson-mashina tekshiruvi talab etiladigan RPC interfeysi ichida ajratib oluvchini chaqirish
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Interfeys tavsifi

### Vosita va ajratib oluvchi

- `DEFAULT_CAPTCHA_PATH`: standart ravishdagi challenger yaratish marshruti yo'li `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: bosish javobining kengaytirilgan yuklamasi uchun ruxsat etilgan maksimal bayt soni
- `CaptchaLayer(cap, path?)`: `@srv.Layer` ni amalga oshiradi, `POST <path>` so'rovlarini to'sib, `icode` kodlangan challenger qaytaradi va `Cache-Control: no-store` ni belgilaydi, shuningdek, keyingi RPC uchun tekshiruv backendini kiritadi
- `Captcha()`: tasdiqlash kodlash o'tishini belgilovchi tur
- `extract_captcha(ctx)`: `ctx.captcha_answer()` dan bosish javobini dekodlab tekshiradi (bir xil partiyada faqat bir marta tekshiriladi); mavjud bo'lmasa yoki tekshiruv muvaffaqiyatsiz bo'lsa, yangi challenger yaratiladi va kodlangan yuklama bilan `Status(Captcha, ...)` tashlanadi

### Chiziqli protokol va kodlash yordamchilari

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: o'zgarmas uzunlikdagi 16 baytli tasdiqlash kodlash urug'ini o'rab oluvchi tur
- `WireKind` / `WireRound` / `WireChallenge`: oldki qism `Captcha.hix` bilan moslashtirilgan challenger chiziqli protokol strukturalari; `icode_encode()` va `icode_decode(bytes, limit?)` ni qo'llab-quvvatlaydi
- `ClickAnswer`: oldki qism yuborgan javob strukturasini, `seed` va `clicks` koordinatalari massivini o'z ichiga oladi
- `encode_challenge(ch)`: `@captcha.Challenge` ni `WireChallenge` ga aylantirib baytlarga kodlaydi
- `decode_click_answer(bytes)`: mijoz javobini dekodlab `(seed, Array[@captcha.Click])` qaytaradi
