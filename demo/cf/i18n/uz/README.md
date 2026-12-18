# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core) asosida Cloudflare Workers Wasm-GC da ishlaydigan ikkilik RPC va tasdiqlash kodi interfeyslarining backend namunasi, shuningdek `cloudflare:sockets` orqali PostgreSQL va Valkey tugunlarini aniqlash (statik fayllar host qilinmaydi).

Dinamik so‘rovlar JSPI bo‘lmagan callback ko‘prigi orqali MoonBit korutinalariga o‘tkaziladi, bu tabiiy kirish nuqtasi bilan bir xil biznes yo‘nalishi va ko‘p tugunli nosozlikdan o‘tishni ta‘minlaydi

Frontend bilan birgalikda sinov o‘tkazishda (masalan, `Captcha.hix`) `~/rs/any/webc` katalogida `bun dev` komandasini ishga tushiring va uni `18762` portini standart tarzda kuzatuvchi `bun demo/cf/dev.js` bilan birga foydalaning

## Arxitektura va qayta foydalanish

- Turli maqsadlar uchun sonda moslashtirish kutubxonasi [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): `PG_URL` va `VK_URL` ni tahlil qilish hamda ko‘p tugunli aniqlash mantiqini o‘rab oladi; ushbu misol va [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) tomonidan birgalikda chaqiriladi
- Kirish yelim moduli [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): modul boshlanganda `@cf_sock.init_cf_sockets()`, `@demo_db.register()` va yo‘nalish fabrikasini ro‘yxatga oladi, shuningdek, xostga `cf_on` va `http_start` ni eksport qiladi
- Soket ko‘prigi kirish nuqtasi [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): sof HTTP ko‘prigi asosida `cloudflare:sockets` ulanadi, so‘rovlar esa [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) tomonidan bevosita ko‘prik qatlamiga yuboriladi
- Umumiy skriptlar va sinov yordamchilari: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) ikkilik ramkalar kodlash-dekodlash hamda funksiya identifikatorlarini tahlil qilishni ta‘minlaydi, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) `workerd` ish katalogini yig‘adi, [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) esa mahalliy simulyatsiya xizmatini taqdim etadi

## Unumdorlik va hajmni optimallashtirish

- Ichki SIMD128 ko‘rsatmalari: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) `wasm` va `wasm-gc` maqsadlari uchun [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) ni yoqadi hamda `@simd` vektor ko‘rsatmalari yordamida bufer baytlarini qidirishni tezlashtiradi
- Birlashtirilgan optimallashtirish sozlamalari: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) va [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) Cloudflare Workers tomonidan qo‘llab-quvvatlanadigan xususiyatlar to‘plamini yuritadi; [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) va [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) ularni standart ravishda yoqadi
- Chiqarishda kesib tashlash va debug muvozanati: Release qurilishida `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` va `--strip-*` yoqilib debug bo‘limlari olib tashlanadi; Debug qurilishida `-O1 -g` ishlatilib debug belgilari saqlanadi, skript esa `--opt` orqali optimallashtirish darajasini o‘zgartirishni qo‘llab-quvvatlaydi
- Ulanish bosqichidagi satrlarni optimallashtirish: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) `use-js-builtin-string` va `imported-string-constants` ni yoqadi, bu `wasm_esm_integration_builtins` bilan birgalikda satrlar ko‘prigi hajmini kamaytiradi

## Sozlamalar tushuntirmasi

- Maqsad Worker nomi: mahalliy `demo/cf/conf/cf/CF.js` da `CF_NAME` eksport qilinadi yoki `CF_WORKER_NAME` atrof-muhit o‘zgaruvchisi orqali almashtiriladi; sozlanmagan taqdirda [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) dan foydalaniladi
- Interfeys ma’lumotnomalari: `~/.config/token/cf.js` da `CF_TOKEN` va `CF_ID` eksport qilinadi
- Ma'lumotlar bazasi va keshni aniqlash: `demo/cf/conf/cf/env.js` faylida yoki muhit o'zgaruvchilari orqali `PG_URL`, `VK_URL` ni sozlang, bir necha teng qiymatli tugunlarni inglizcha vergul bilan ajrating, [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) ularni `secret_text` sifatida tanib olib, yuklab bog'laydi

```sh
# Ko'p tugunli ulanish qatori misoli
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Ishga tushirish va joriy etish

```sh
# demo/native va demo/cf ni qamrab oluvchi uddan-ugga testlarni bajarish (SIMD128, RPC, tasdiqlash kodi va nosozlikdan o‘tishni tekshirish)
bun test ./demo/test.js

# Mahalliy workerd rivojlanish xizmatini ishga tushirish (standart tarzda http://127.0.0.1:18762 ni kuzatadi)
bun demo/cf/dev.js

# Debug va Release optimallashtirish darajalarida mahsulotlarni alohida kompilyatsiya qilish
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Optimallashtirilgan paketni Cloudflare Workers'ga yuklab joriy etish va onlayn tekshiruvni ijro etish
bun demo/cf/dist.js
```
