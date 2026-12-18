# lru

To'liq MoonBit'da amalga oshirilgan yuqori unumdor universal LRU kachirlash kutubxonasi bo'lib, Native va Wasm-GC maqsadlarini birgalikda qo'llab-quvvatlaydi.

Statik indeks massivini ikki yo'nalishli ro'zichan indekslari va bo'sh uyalar qayta tiklanadigan ro'zichani bilan uyg'unlashtiruvchi dizayndan foydalanadi; isish bosqichidan keyin o'qish, yozish va chiqarish amallari o'rtacha doimiy vaqt ichida bajariladi hamda tugun obyektlari tez-tez ajratilmaydi; elementlar chiqarilganda, o'chirilganda yoki sig'im qisqartirilganda, GC ularni o'z vaqtida qaytarib olishi uchun kalit-qimmat havolalari avtomatik ravishda tozalanadi.

## Foydalanish misoli

`moon.pkg` ga kiritish:

```moonbit
import {
  "anydb/api/lru",
}
```

Sig'umi aniq belgilangan kachirlashni yaratish, o'qishda urilishni ko'tarish hamda chiqarish uchun uyalar ochiqdan-ochiq ajratish:

```moonbit
// Sig'imi cheklangan kachirlashni yaratish va kalit-qimmat juftliklarini yozish
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// O'qishda urilish elementni eng so'nggi foydalanilgan tomonga o'tkazadi, `peek` esa asl tartibni saqlab qoladi
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Yangi element yozilishidan oldin eng uzoq vaqt foydalanilmagan elementni oldindan chiqarish orqali tashqi tozalash xarajatlarini birlashtirish mumkin
let pre_evict = cache.evict_if_full()
```

## Dizayn va unumdorlik

- Pastki qatlamda ikki yo'nalishli ro'zichanini saqlash uchun dastgoh ko'rsatkichlari o'rniga butun sonli indekslardan foydalaniladi; bu GC skanerlash yukini kamaytirib, kachirlashning lokaligini oshiradi.
- Bo'sh uyalar ro'zichani `Map[K, Int]` indeksi bilan uyg'un ishlab, `get`, `put` va `remove` amallarining murakkabligini doimiy darajada saqlaydi.
- `evict_if_full()` va `pop_lru()` funksiyalari taqdim etiladi; ular yuqori qatlamga (masalan, PostgreSQL'ning oldindan kompilyatsiya qilingan bayonotlar kachirlashiga) chiqarish sodir bo'lganda yopilgan bayonotlar haqidagi xabarlarni bir xil tarmoq qaytishiga birlashtirish imkonini beradi.
- Ish vaqtida sig'umni dinamik o'zgartirish (`resize`) hamda sig'umi nol bo'lgan holda kachirlashni o'chirish rejimini qo'llab-quvvatlaydi.

## Interfeys tavsifi

### Qurish va sig'umni tekshirish

- `Lru(capacity)`: Elementlar sonining maksimal qiymatiga ko'ra kachirlashni quradi; musbat bo'lmagan sig'um kachirlash xatti-h
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`：sig'imga so'rov yuborish yoki dinamik qisqartirish; chegara oshilganda LRU tartibida chiqarib tashlangan elementlar ro'yxatini qaytaradi

### O'qish, yozish va chiqarib tashlash amallari

- `get(key)` / `peek(key)` / `contains(key)`：elementni qidirish; faqat `get` so'nggi ishlatish tartibini yangilaydi
- `peek_mru()` / `peek_lru()`：tartibni o'zgartirmasdan boshidagi va oxirgidagi elementlarni ko'rish
- `iter()`：so'nggi ishlatilganidan eng uzoq vaqt ishlatilmaganigacha bo'lgan tartibda kalit-qimmat juftliklari bo'yicha yo'l olish
- `put(key, val)` / `get_or_insert(key, init)`：ma'lumot yozish yoki kechiktirilgan boshlang'ich qiymat berish; sig'im to'lganda chiqarib tashlangan eski kalit-qimmat juftligini qaytaradi
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`：aniq chiqarib tashlash, bitta elementni o'chirish yoki ichki saqlashni qayta boshlash

Manba kod va sinovlar [lru](https://atomgit.com/anydb/api/tree/main/lru) sahifasida.
