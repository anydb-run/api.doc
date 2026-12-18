# demo/cf

Бекенд пример врз основа на [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) кој извршува бинарни RPC и капчиња интерфејси во Cloudflare Workers Wasm-GC, и преку `cloudflare:sockets` ги детектира PostgreSQL и Valkey јазлите (не хостира статички датотеки).

Динамичките барања влегуваат во корутините на MoonBit преку мост за не-JSPI повратни повици, овозможувајќи рутинг на бизнисот и префрлање при квара на повеќе јазли конзистентно со нативниот влез.

За спојно тестирање на предниот дел (на пример `Captcha.hix`), извршете `bun dev` во `~/rs/any/webc` заедно со `bun demo/cf/dev.js`, кој по подразбирање го слуша пристаништето `18762`.

## Архитектура и повторна употреба

- Библиотека за приспособување на сонди меѓу цели [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): ја инкапсулира парсинг-логиката за `PG_URL` и `VK_URL` како и логиката за детекција на повеќе јазли, и може да ја користат и овој пример и [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Влезен код за спојување [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): при иницијализација на модулот ги регистрира `@cf_sock.init_cf_sockets()`, `@demo_db.register()` и фабриката за рутирање, а на хостот го извезува `cf_on` и `http_start`
- Влез за мостот на сокетите [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): врз основа на чисто HTTP мостување, се монтира `cloudflare:sockets`, а [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) директно ги пренасочува барањата кон слојот на мостот.
- Јавни скрипти и помошни алатки за тестирање: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) е задолжен за кодирање и декодирање на бинарните рамки и парсинг на ознаките на функциите, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) го составува работниот каталог за `workerd`, а [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) обезбедува локална симулирана услуга

## Оптимизација на перформансите и големина

- Инлајн SIMD128 инструкции: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) ги активира [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) за целите `wasm` и `wasm-gc` и ги користи векторските инструкции `@simd` за забрзување на пребарувањето на бајти во баферот
- Единствени претходно зададени оптимизации: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) и [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) го одржуваат списокот на карактеристики поддржани од Cloudflare Workers, а [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) и [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) ги активираат по подразбирање
- Рамнотежа меѓу отстранување при објавување и дебагирање: Release изградбата ги активира `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` и `--strip-*` за отстранување на дебагирачките сегменти; Debug изградбата користи `-O1 -g` за зачувување на дебагирачките симболи, а скриптите овозможуваат преку `--opt` да се надпише нивото на оптимизација
- Оптимизација на низите во фаза на поврзување: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) ги активира `use-js-builtin-string` и `imported-string-constants`, а во комбинација со `wasm_esm_integration_builtins` го намалува обемот на мостот за низи

## Упатство за конфигурација

- Име на целниот Worker: извезете `CF_NAME` во локалниот `demo/cf/conf/cf/CF.js` или надпишете го преку променливата на околината `CF_WORKER_NAME`; кога не е конфигурирано, се користи [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Овластувања за интерфејсот: извезете `CF_TOKEN` и `CF_ID` во `~/.config/token/cf.js`
- Детектирање на база на податоци и кеш: во `demo/cf/conf/cf/env.js` или преку променливи на околината поставете ги `PG_URL` и `VK_URL`; за повеќе рамноправни јазли користете англиски запирки за раздвојување, а [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) ќе ги препознае како `secret_text` и ќе ги прикачи при врзувањето

```sh
# Пример за низа за поврзување со повеќе јазли
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Извршување и деплоирање

```sh
# Извршува крај-до-крај тестирање што ги опфаќа demo/native и demo/cf (проверува SIMD128, RPC, капчиња и префрлање при квара)
bun test ./demo/test.js

# Покренува локален развоен сервис workerd (по подразбирање слуша на http://127.0.0.1:18762)
bun demo/cf/dev.js

# Компилирање на производите со оптимизациски нивоа Debug и Release
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Пакување и оптимизација, прикачување и деплоирање на Cloudflare Workers, по што се извршува онлајн проверка
bun demo/cf/dist.js
```
