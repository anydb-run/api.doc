# demo/db

`native`, `wasm` va `wasm-gc` maqsadlari o‘rtasida ishlaydigan maʼlumotlar bazasi va keshni aniqlash moslashtirish kutubxonasi, komanda qatori mahalliy xizmatlari bilan chekka funksiyalar kirish nuqtalari o‘rtasidagi takroriy ulanish kodini yo‘qotish uchun mo‘ljallangan.

U PostgreSQL va Valkey tengdosh tugunlari bilan ulanishni tashkil etish hamda aniqlash amaliyotlarini [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe) ga ro‘yxatga oladi, shu tariqa asosiy biznes paketida maʼlumotlar bazasi mijoziga hech qanday bog‘liqlik qolmaydi.

## Ishlatish va interfeys

U host kirish paketining `moon.pkg` fayliga kiritilgach, xizmat ishga tushirilish bosqichida bir marta ro‘yxatdan o‘tkazish kifoya:

```moonbit
// Xizmatni boshlashda maʼlumotlar bazasi va keshni aniqlash ganchlarini ro‘yxatdan o‘tkazish
@demo_db.register()

// Shuningdek, aniqlashni bajarish uchun ulanish ketma-ketligini bevosita uzatish mumkin (vergul bilan ajratilgan bir nechta tengdosh tugun manzillarini qo‘llab-quvvatlaydi)
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Interfeysning qaytaradigan qiymatlari shartnomasi quyidagicha:

- Kirish bo‘sh yoki to‘liq bo‘sh elementlardan iborat bo‘lsa, `"skipped"` qaytariladi

- Barcha tengdosh tugunlar ketma-ket tahlil qilinib, `@pg.PeerClient::connect` (`SELECT version()` bajariladi) yoki `@vk.PeerClient::connect` (`@vk.ping` bajariladi) chaqiriladi; birinchi tugunga ulanib bo‘lmasa, keyingi tugunga avtomatik o‘tish amalga oshiriladi

- Aniqlash muvaffaqiyatli bo‘lsa, `"ok: <serverdan qaytarilgan matn>"` qaytariladi, muvaffaqiyatsiz bo‘lsa, `"err: <xato xabari>"` qaytariladi

Ulanishning qo‘shimcha parametrlari (masalan, TLS, vaqt cheklovi va autentifikatsiya) [pg](https://atomgit.com/anydb/api/tree/main/pg) hamda [vk](https://atomgit.com/anydb/api/tree/main/vk) paketlaridagi URI tahlilchilaridan qayta foydalaniladi.
