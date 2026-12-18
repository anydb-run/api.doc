# lb

To'liq MoonBit'da amalga oshirilgan yuklama taqsimoti va eksponensial qaytarish algoritmlari kutubxonasi; tashqi bog'liqliklar yo'q, Native, Wasm-GC, Wasm va JS maqsadlarini bir vaqtda qo'llab-quvvatlaydi.

Silliq vaznli aylanma tanlash, teng ehtimollik va vaznli tasodifiy aralashtirish hamda silkinishli kesilgan eksponensial qaytarish algoritmlari ajratib olingan; tizim soatiga yoki tasodifiylik manbasiga bog'lanmaganligi tufayli deterministik yagona testlar va platformalararo qayta ishlatish osonlashadi.

## Foydalanish misoli

`moon.pkg` ga kiritish:

```moonbit
import {
  "anydb/api/lb",
}
```

Eksponensial qaytarish va silliq vaznli aylanma tanlash rejalashtiruvchisini sozlash:

```moonbit
// attempt-inci qayta ulanish kechikishini hisoblash; yuqori chegara bilan cheklanadi va silkinish strategiyasi qo'llanadi
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Vaznlarga muvofiq silliq vaznli aylanma tanlash rejalashtiruvchisini yaratish
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Nomzod tugunlar kesimining nosozlikdan o'tish tartibini joyida hisoblash
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoritmlar va xususiyatlar

- `Swrr` barcha tugun vaznlari teng bo'lganda doimiy vaqtda ishlaydigan kursor aylanma tanlash tez yo'lidan foydalanadi; vaznlar teng bo'lmasa silliq taqsimotni saqlab, yuqori vaznli tugunlarning uzluksiz keskin yuklanishini oldini oladi
- `Swrr::order_subset`, `uniform_shuffle` va `weighted_shuffle` indekslar oraliqi asosida joyida qayta tartiblashni qo'llab-quvvatlaydi; qo'shimcha kesim ajratilishsiz
- `Backoff::delay_ms` bitli amallar yordamida yuqori chegarani kesib, `Int64` arifmetikasi orqali siljitish oshib ketishidan saqlaydi; `None`, `Full` va `Equal` silkinish rejimlarini qo'llab-quvvatlaydi

## Interfeys izohi

### Kesilgan eksponensial qaytarish

- `Jitter`: silkinish rejimi enum (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: sozlamani tuzish va qaytarish vaqtini millisekundda hisoblash

### Silliq vaznli aylanma tanlash va aralashtirish

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: rejalashtiruvchi holatini tuzish va qayta o'rnatish
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: keyingi tugunni tanlash yoki nomzod kesim uchun ustunlik tartibini belgilash
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: qaytarib qo'ymasdan teng vaznli va vaznli aralashtirish

### Xatolik turlari

- `LbError`: `InvalidBackoff` va `InvalidWeights` larni o'z ichiga oladi, `message()` uslubini taqdim etadi

Manba kod va testlar [lb](https://github.com/anydb-run/api/tree/main/lb) da.
