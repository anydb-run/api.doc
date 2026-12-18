# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core) нигезендә Cloudflare Workers Wasm-GC эчендә икеле RPC һәм captcha-интерфейслары эшләтүче бэкенд мисалы; `cloudflare:sockets` аша PostgreSQL һәм Valkey төеннәрен ачыклау (статик файллар хостланмый).

Динамик сораулар JSPI-га карамаган кайтару күпере аша MoonBit корутиннарына кертелә, шул ук төп керешкә бәйле бизнес юнәлешен һәм берничә төен арасындагы хата күчешен тәэмин итә.

Фронтенд белән бергә сынау өчен (мәсәлән, `Captcha.hix`), `~/rs/any/webc` катламында `bun dev` командасын эшләтегез, аны стандарт рәвештә `18762` порт тыңлаучы `bun demo/cf/dev.js` белән бергә кулланыгыз.

## Архитектура һәм кабат куллану

- Төрле максатлар өчен зондлау адаптациясе китапханәсе [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): `PG_URL` һәм `VK_URL` параметрларын аңлату, шулай ук берничә төенне тикшерү логикасын каплап, бу мисал белән [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) тарафыннан уртак кулланыла
- Керү «ябыштыргычы» [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): модуль башланганда `@cf_sock.init_cf_sockets()`, `@demo_db.register()` һәм маршрутлау фабрикасын теркәү, шулай ук хостка `cf_on` белән `http_start` функцияләрен чыгару
- Сокет күпере кереше [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): саф HTTP күпере нигезендә `cloudflare:sockets` тоташтырыла, ә [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) сорауларны турыдан-туры күпер катламына җибәрә
- Уртак скриптлар һәм тест ярдәмчеләре: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) бинар кадрларны кодлау-кодтан чыгару һәм функция билгеләрен аңлату өчен җаваплы; [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) `workerd` эшләү каталогын җыя; [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) җирле симуляция хезмәтен тәэмин итә

## Җитештерүчәнлекне һәм күләмне оптимальләштерү

- Эчкә кушылган SIMD128 күрсәтмәләре: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) `wasm` һәм `wasm-gc` максатлары өчен [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) модулен активлаштыра һәм `@simd` вектор күрсәтмәләре ярдәмендә буфердагы байтларны эзләүне тизләтә
- Бердәм оптимальләштерү алдан билгеләнмәләре: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) һәм [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) Cloudflare Workers тарафыннан хупланган үзенчәлекләр җыелмасын алып бара; аларны [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) һәм [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) стандарт рә
- Чыгару кисүләнәсе белән төзәтүне тигезләү: Release төзелешендә `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` һәм `--strip-*` кулланылып, төзәтү сегментлары алына; Debug төзелешендә `-O1 -g` кулланылып, төзәтү символлары саклана, скрипт оптимизация дәрәҗәсен `--opt` аша алыштыру ягъялый
- Бәйләү чорында җөмләрне оптимальләштерү: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) файлында `use-js-builtin-string` һәм `imported-string-constants` активлаштырыла, бу `wasm_esm_integration_builtins` белән бергә җөмләләр көперчәсе күләмен киметә

## Конфигурация аңлатмасы

- Максат Worker исеме: локаль `demo/cf/conf/cf/CF.js` файлында `CF_NAME` экспортлана, яки `CF_WORKER_NAME` мохит үзгәрмәле аша алыштырыла, көйләнмәгән очракта [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) файлына кайтыла
- Интерфейс раслау мәгълүматлары: `~/.config/token/cf.js` файлында `CF_TOKEN` һәм `CF_ID` экспортлана
- Мәгълүмат базасы һәм кэшны ачыклау: `demo/cf/conf/cf/env.js` файлында яки мохит үзгәрмәләрендә `PG_URL`, `VK_URL` кыйммәтләрен билгеләгез; берничә тиңдәш төенне инглизчә өтер белән аерыгыз, [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) аларны `secret_text` итеп танып, йөкләп бәйли

```sh
# Берничә төенле тоташу җепселе үрнәге
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Эшләтү һәм урнаштыру

```sh
# demo/native һәм demo/cf өчен очтан-очка тестларны үткәрү (SIMD128, RPC, captcha һәм хата күчешен тикшерү)
bun test ./demo/test.js

# Җирле workerd үстерү хезмәтен эшләтү (стандарт рәвештә http://127.0.0.1:18762 тыңлана)
bun demo/cf/dev.js

# Продуктларны Debug һәм Release оптимизация дәрәҗәләрендә аерым компиляцияләү
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Оптимизацияләп пакетлау, Cloudflare Workers-ка йөкләп урнаштыру һәм онлайн тикшерүне үткәрү
bun demo/cf/dist.js
```
