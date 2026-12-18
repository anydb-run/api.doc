# demo/cf

Бекенд пример, базиран на [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), който изпълнява двоичен RPC и капча интерфейс в Cloudflare Workers Wasm-GC, като чрез `cloudflare:sockets` открива възли на PostgreSQL и Valkey (без хостване на статични файлове).

Динамичните заявки преминават през мост за обратни повиквания без JSPI към корутините на MoonBit, осигурявайки маршрутизация на бизнеса и превключване при отказ на множество възли, съвпадаща с нативния вход.

За съвместна отладка на фронтенда (напр. `Captcha.hix`) изпълнете `bun dev` в `~/rs/any/webc` и използвайте заедно с `bun demo/cf/dev.js`, който по подразбиране слуша порт `18762`.

## Архитектура и повторно използване

- Библиотека за адаптация на сонди към различни цели [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): инкапсулира разбора на `PG_URL` и `VK_URL`, както и логиката за откриване на множество възли, и се използва както от този пример, така и от [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Входен свързващ код [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): при инициализацията на модула регистрира `@cf_sock.init_cf_sockets()`, `@demo_db.register()` и фабриката за маршрути, а също така експортира `cf_on` и `http_start` към хост средата
- Входна точка за сокет моста [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): върху основния чист HTTP мост се монтира `cloudflare:sockets`, а [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) препраща заявките директно към слоя на моста
- Общи скриптове и помощни средства за тестване: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) отговаря за кодиране и декодиране на бинарни кадри и за разбора на идентификатори на функции, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) изгражда работната директория на `workerd`, а [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) предоставя локална симулирана услуга

## Оптимизация на производителността и размера

- Вградени SIMD128 инструкции: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) активира [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) за целите `wasm` и `wasm-gc` и ускорява извличането на байтове от буфера чрез векторните инструкции `@simd`
- Единни предварително зададени оптимизации: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) и [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) поддържат набора от функции, поддържани от Cloudflare Workers, а [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) и [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) ги активират по подразбиране
- Баланс между съкращаване при издаване и отстраняване на грешки: при Release се активират `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` и `--strip-*` за премахване на отладъчните секции; при Debug се използва `-O1 -g` за запазване на отладъчните символи, а скриптовете позволяват нивото на оптимизация да бъде презаписано чрез `--opt`
- Оптимизация на низове по време на свързване: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) активира `use-js-builtin-string` и `imported-string-constants` и в комбинация с `wasm_esm_integration_builtins` намалява размера на моста за низове

## Обяснение на конфигурацията

- Име на целевия Worker: експортирайте `CF_NAME` в локалния файл `demo/cf/conf/cf/CF.js` или го презапишете чрез променливата на средата `CF_WORKER_NAME`; ако не е зададено, се използва [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Данни за удостоверяване на интерфейса: експортирайте `CF_TOKEN` и `CF_ID` в `~/.config/token/cf.js`
- Проучване на базата данни и кеша: задайте `PG_URL` и `VK_URL` в `demo/cf/conf/cf/env.js` или чрез променливи на средата; при множество равнопоставени възли ги разделете с английска запетая. [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) ще ги разпознае като `secret_text` за качване и свързване

```sh
# Пример за верига за свързване с множество възли
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Пускане и внедряване

```sh
# Изпълнете end-to-end тестове, покриващи demo/native и demo/cf (валидират SIMD128, RPC, капча и превключване при отказ)
bun test ./demo/test.js

# Стартирайте локалната развойна услуга workerd (по подразбиране слуша http://127.0.0.1:18762)
bun demo/cf/dev.js

# Компилирайте продуктите поотделно с оптимизационни нива Debug и Release
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Опаковайте и оптимизирайте, качете и внедрете в Cloudflare Workers и извършете онлайн проверка
bun demo/cf/dist.js
```
