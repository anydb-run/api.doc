# crc

To'liq MoonBit'da yozilgan siklik ortiqcha tekshiruv kutubxonasi, Native, Wasm-GC, Wasm va JS maqsadlarini qo'llab-quvvatlaydi.

CRC16-XMODEM, CRC16-CCITT-FALSE, shuningdek parallel jadval izlash orqali optimallashtirilgan CRC32 va CRC32C ichiga joylangan; bundan tashqari, inkremental oqim hisoblagichi va GF(2) matritsalarini birlashtirish interfeysi taqdim etiladi.

## Ishlatish namunas

`moon.pkg` da kiritish:

```moonbit
import {
  "anydb/api/crc",
}
```

Bir martalik hisoblash yoki bo'laklab inkremental hisoblab tekshiruv yig'indilarini birlashtirish:

```moonbit
// CRC16-XMODEM, CRC32 va CRC32C ni bir martalik hisoblash
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Bo'laklab inkremental hisoblagach, qayta o'rnatib qayta ishlash
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Asl ma'lumot bo'lmasa ham, ikki ma'lumot qismini tekshiruv yig'indisiga birlashtirish
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritm va xususiyatlar

- Barcha interfeyslar `BytesView` ni qabul qiladi, bo'laklab o'qishda nusxalash talab qilinmaydi
- CRC32 va CRC32C bo'lakli jadval izlash asosidagi asosiy sikldan foydalanadi; har iteratsiyada bir nechta bayt bir vaqtda qayta ishlaniib, katta hajmdagi ma'lumotlarni qayta ishlash unumdorligini oshiradi
- `crc32_combine` va `crc32c_combine` GF(2) matritsasi tezkor darajaga ko'tarishiga asoslangan bo'lib, bo'laklangan tekshiruv yig'indilarini logarifmik vaqt ichida birlashtiradi

## Interfeyslar tavsifi

### O'n olti bitli tekshiruv

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: bayt bo'lagi yoki sof ASCII satrining CRC16-XMODEM ini bir martalik hisoblaydi (dastlabqi qiymat butunlay nolga teng, klaster yuvalari uchun hash hisoblashga mos)
- `crc16_ccitt(data)`: CRC16-CCITT-FALSE ni bir martalik hisoblaydi
- `Crc16::xmodem()` / `Crc16::ccitt()`: inkremental hisoblagichni yaratadi; `update(chunk)`, `finalize()`, `reset()` bilan birgalikda ishlatiladi

### O'ttiz ikki bitli tekshiruv

- `crc32(data)` / `crc32c(data)`: IEEE 802.3 va Castagnoli tekshiruv yig'indilarini bir martalik hisoblaydi
- `Crc32::ieee()` / `Crc32::castagnoli()`: inkremental hisoblagichni yaratadi; `update(chunk)`, `finalize()`, `reset()` bilan birgalikda ishlatiladi
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: yonma-yon joylashgan ikki bo'lakning tekshiruv yig'indisini ulangan ma'lumotlarning tekshiruv yig'indisiga birlashtiradi

Manba kod va testlar [crc](https://github.com/anydb-run/api/tree/main/crc) da ko'rish mumkin.
