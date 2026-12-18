# icode-gen

`anydb/icode` statik kod generatsiya komanda chizig'i vositasi, `moonbitlang/parser` rasmiy sintaksis asosida `#icode.*` tashqi atributlarni tahlil qilib, refleksiysiz kodlash-dekodlash kodini yaratadi.

## Oʻrnatish

```bash
moon install anydb/icode/icode-gen
```

Standart ravishda `~/.moon/bin/icode-gen` ga oʻrnatiladi.

## Komanda chizigʻidan foydalanish

Loyiha ildiz katalogida yoki belgilangan katalogda bajaring:

```bash
# Joriy katalogni skanerlab, *.icode.mbt fayllarini generatsiya yoki yangilash
icode-gen

# Faqat belgilangan paket yoki fayllarni skanerlash
icode-gen src/model.mbt lib/

# Generatsiya qilingan fayllarning soʻnggi ekanligini tekshirish (CI uchun mos; muddati oʻtganda nolga teng boʻlmagan chiqish kodi qaytariladi)
icode-gen --check
```

## Sozlash va annotatsiyalar

`#icode.*` dan foydalaniladigan paket katalogida `moon.pkg` ni sozlang (ikki bosqichli tashqi vosita atributlari tabiiy ravishda ogohlantirishsiz, shu sababli hech qanday kompilyator ogohlantirishini o'chirish shart emas):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` paket katalogidagi `moon.pkg` ichidagi `@alias` ni avtomatik oʻqiydi (standart — `@icode`; agar `"anydb/icode/lib"` bevosita import qilingan va alias koʻrsatilmagan boʻlsa, `@lib` ishlatiladi).

Qoʻllab-quvvatlanadigan tur va maydon annotatsiyalari:

- `#icode._`: kodlovchi va dekodlovchini bir vaqtda yaratadi
- `#icode.encode` / `#icode.decode`: faqat kodlash yoki faqat dekodlash mantig'ini yaratadi (alohida yoki birgalikda belgilash mumkin)
- `#icode.default` (struktura yoki oxirgi maydonga qo'llanilganda): eski ma'lumotlarni dekodlashda yetishmayotgan oxirgi maydonlarni `Default::default()` orqali to'ldirishga imkon beradi
- `#icode.default(expr)` (maydonga qo'llanilganda): yetishmayotgan maydonni o'ziga xos standart ifoda bilan dastlablash mumkin
- `#icode.skip`: ushbu maydonni serializatsiya va deserializatsiya qilishdan o'tkazib yuboradi

## Kataloglarni skanerlash qoidalari

`icode-gen` faqat oddiy `.mbt` manba kodlarini qayta ishlaydi, `*.icode.mbt`, `*_test.mbt` va `*_wbtest.mbt` fayllarini tashlab oʻtadi. Skanerlash paytida quyidagi qurilish, bogʻliqlik va yashirin kataloglar avtomatik tashlab oʻtiladi, shuningdek, uzilgan havolalardan xatolik chiqmasligi uchun simvolik havolalarga kirmaydi:

- `.` bilan boshlanadigan barcha kataloglar (masalan, `.git`, `.mooncakes`, `.repos`, `.agents`)
- `_build`, `target`, `node_modules`, `doc`, `_tmpl` hamda `*.dSYM` kabi debug belgilari kataloglari
