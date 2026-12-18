# demo/native

Namuna ilovaning native HTTP backend kirish nuqtasi; u ikkilik RPC interfeysi yo‘nalishlari, tasdiqlash kodi nuqtasi hamda native jarayonlarni boshqarish parametrlarini qo‘llab-quvvatlaydi (statik fayllarni joylashtirmaydi).

Xizmat ishga tushirilganda [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) ni chaqirib tekshirish ilgaklarini ro‘yxatdan o‘tkazadi, shu orqali native muhitda [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf) bilan bir xil PostgreSQL va Valkey’ning nosozlikda almashtirishni aniqlash logikasini ishga tushiradi.

Frontendni birgalikda sinovdan o‘tkazishda (masalan, `Captcha.hix`) `~/rs/any/webc` katalogida `bun dev` komandasini ishga tushiring va uni standart holatda `18762` portini kuzatuvchi ushbu backend xizmati bilan birgalikda foydalaning.

## Konfiguratsiya parametrlari

Kuzatish manzili va backend ulanish manzilini atrof-muhit o‘zgaruvchilari orqali boshqarish mumkin:

- `HOST` va `PORT`: kuzatish hosti hamda porti, standart qiymatlar — `127.0.0.1` va `18762`

- `PG_URL` va `VK_URL`: ixtiyoriy PostgreSQL / Valkey ulanish satri, vergul bilan ajratilgan bir nechta tengdosh tugun manzillarini qo‘llab-quvvatlaydi

- `REUSE_PORT` va `PIN_CPU`: portdan qayta foydalanish kaliti va CPU yadrosiga bog‘lash raqami

- `CTRL_UDS` va `READY_FILE`: boshqaruv soketi yo‘li va tayyorlik porti haqidagi bildirishnoma fayli, test skriptlari xizmat ishga tushishini sinxron kutishi uchun

## Qurish va testlash

```sh
# Native backendni kompilyatsiya qiling va ishga tushiring (standart holatda http://127.0.0.1:18762 manzilida kuzatadi)
moon run --target native demo/native

# demo/native va demo/cf ni qamrab oluvchi uchdan-uchgacha testlarni ishga tushirish
bun test ./demo/test.js
```
