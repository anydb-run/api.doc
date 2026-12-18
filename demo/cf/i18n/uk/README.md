# demo/cf

Бекенд-приклад на основі [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) для запуску двійкового RPC та інтерфейсів CAPTCHA у середовищі Cloudflare Workers Wasm-GC, а також виявлення вузлів PostgreSQL і Valkey через `cloudflare:sockets` (без хостингу статичних файлів).

Динамічні запити через мост зворотного дзвінка (не JSPI) надходять у корутини MoonBit, забезпечуючи бізнесову маршрутизацію та багатовузлове переключення при збою, відповідні до нативного входу.

Для спільного налагодження фронту (наприклад, `Captcha.hix`) виконайте `bun dev` у `~/rs/any/webc` разом із `bun demo/cf/dev.js`, який за замовчуванням прослуховує порт `18762`.

## Архітектура та повторне використання

- Бібліотека адаптації зондів для різних цілей [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): інкапсулює розбір `PG_URL` і `VK_URL` та логіку виявлення кількох вузлів, спільно використовується цим прикладом і [demo/native](https://github.com/anydb-run/api/tree/main/demo/native).
- Вхідний «клей» [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): під час ініціалізації модуля реєструє `@cf_sock.init_cf_sockets()`, `@demo_db.register()` і фабрику маршрутів, а також експортує в хост `cf_on` і `http_start`.
- Вхідна точка мосту сокетів [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): на основі чистого HTTP-мосту підключено `cloudflare:sockets`, а [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) безпосередньо пересилає запити до шару мосту
- Спільні скрипти та допоміжні засоби тестування: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) відповідає за кодування/декодування бінарних кадрів і розбір ідентифікаторів функцій, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) формує каталог виконання `workerd`, а [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) надає локальний симульований сервіс.

## Оптимізація продуктивності та розміру

- Вбудовані інструкції SIMD128: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) для цілей `wasm` і `wasm-gc` активує [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm), прискорюючи пошук байтів у буфері завдяки векторним інструкціям `@simd`.
- Єдиний набір оптимізацій: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) і [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) підтримують набір функцій, сумісних із Cloudflare Workers, а [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) і [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) активують його за замовчуванням.
- Баланс урізання у релізі та налагодження: збірка Release активує `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` і `--strip-*` для видалення налагоджувальних сегментів; збірка Debug використовує `-O1 -g`, щоб зберегти символи налагодження, а скрипт підтримує перевизначення рівня оптимізації через `--opt`.
- Оптимізація рядків на етапі зв'язування: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) увімкнуло `use-js-builtin-string` і `imported-string-constants`, що разом із `wasm_esm_integration_builtins` зменшує розмір мостика для рядків.

## Пояснення конфігурації

- Ім'я цільового Worker: експортуйте `CF_NAME` у локальному `demo/cf/conf/cf/CF.js` або перевизначте через змінну середовища `CF_WORKER_NAME`; якщо конфігурацію не задано, використовується [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js).
- Облікові дані інтерфейсу: експортуйте `CF_TOKEN` і `CF_ID` у `~/.config/token/cf.js`.
- Перевірка БД і кешу: у файлі `demo/cf/conf/cf/env.js` або через змінні середовища встановіть `PG_URL` і `VK_URL`. Кілька рівноправних вузлів розділіть англійськими комами, файл [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) розпізнає їх як `secret_text` для завантаження й прив'язки

```sh
# Приклад рядка підключення для кількох вузлів
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Запуск і розгортання

```sh
# Виконати E2E-тести, що покривають demo/native та demo/cf (перевірка SIMD128, RPC, CAPTCHA та переключення при збої)
bun test ./demo/test.js

# Запустити локальний dev-сервіс workerd (за замовчуванням прослуховує http://127.0.0.1:18762)
bun demo/cf/dev.js

# Зібрати продукти з рівнями оптимізації Debug і Release відповідно
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Упакувати, оптимізувати, завантажити для розгортання в Cloudflare Workers і запустити онлайн-перевірку
bun demo/cf/dist.js
```
