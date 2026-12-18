# demo/cf

Прыклад бэкэнду на аснове [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), які выконвае бінарны RPC і інтэрфейсы каптчы ў Cloudflare Workers Wasm-GC, а праз `cloudflare:sockets` выяўляе вузлы PostgreSQL і Valkey (статычныя файлы не хостяцца).

Дынамічныя запыты праз не-JSPI зваротны мост перадаюцца ў каруціны MoonBit, забяспечваючы той жа бізнес-маршрут і пераключэнне паміж некалькімі вузламі пры збоях, што і ў родным пункце ўваходу.

Для сумеснай распрацоўкі франтэнду (напрыклад `Captcha.hix`) запусціце `bun dev` у `~/rs/any/webc` і выкарыстоўвайце разам з `bun demo/cf/dev.js`, які паводле змаўчання слухае порт `18762`.

## Архітэктура і паўторнае выкарыстанне

- Бібліятэка адаптацыі крыжавых зондаў [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): інкапсулюе разбор `PG_URL` і `VK_URL` а таксама лагіку выяўлення некалькіх вузлоў, выкарыстоўваецца як гэтым прыкладам, так і [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Злучальны код пункта ўваходу [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): пры ініцыялізацыі модуля рэгіструе `@cf_sock.init_cf_sockets()`, `@demo_db.register()` і фабрыку маршрутызацыі, а таксама экспартуе ў хазяйскую асяроддзе `cf_on` і `http_start`
- Пункт уваходу сакетнага моста [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): на аснове чыстага HTTP-моста падключае `cloudflare:sockets`, а [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) непасрэдна перасылае запыты на ўзровень моста.
- Агульныя сцэнарыі і дапаможныя сродкі тэставання: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) адказвае за кадаванне і дэкадаванне бінарных кадраў, а таксама разбор ідэнтыфікатараў функцый; [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) збірае каталог выканання `workerd`; [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) забяспечвае лакальны сэрвіс-мадэлятар

## Аптымізацыя прадукцыйнасці і памеру

- Убудаваныя інструкцыі SIMD128: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) актывуе [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) для мэт `wasm` і `wasm-gc`, паскараючы пошук байтаў у буферы з дапамогай вектарных інструкцый `@simd`
- Адзіныя налады аптымізацыі: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) і [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) падтрымліваюць набор магчымасцей, сумяшчальных з Cloudflare Workers, а [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) і [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) актывуюць іх па змаўчанні
- Баланс паміж абразаннем рэлізнай версіі і адладкай: зборка Release актывуе `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` і `--strip-*` для выдалення адладочных участкаў; зборка Debug выкарыстоўвае `-O1 -g` для захавання адладочных сімвалаў, сцэнарыі дазваляюць перазадаць узровень аптымізацыі праз `--opt`
- Аптымізацыя радкоў на этапе паўязвання: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) актывуе `use-js-builtin-string` і `imported-string-constants` у спалучэнні з `wasm_esm_integration_builtins`, каб скараціць памер моста для радкоў

## Інфармацыя пра налады

- Назва мэтавага Worker: экспартуйце `CF_NAME` у лакальным файле `demo/cf/conf/cf/CF.js` або перазадайце праз зменную асяроддзя `CF_WORKER_NAME`; калі налада не зададзена, выкарыстоўваецца [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Уласныя даныя для інтэрфейсу: экспартуйце `CF_TOKEN` і `CF_ID` у файле `~/.config/token/cf.js`
- Выяўленне баз даных і кэша: у `demo/cf/conf/cf/env.js` або праз зменныя асяроддзя задайце `PG_URL`, `VK_URL`; некалькі раўнапраўных вузлоў раздзяляйце англійскімі коскамі — [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) распазнае іх як `secret_text` для прывязкі пры загрузцы

```sh
# Прыклад канект-стрынга для некалькіх вузлоў
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Запуск і разгортванне

```sh
# Запусціць канцавыя тэсты, якія перакрываюць demo/native і demo/cf (праверка SIMD128, RPC, каптчы і пераключэння пры збоях)
bun test ./demo/test.js

# Запусціць лакальны распрацоўчы сэрвіс workerd (паводле змаўчання слухае http://127.0.0.1:18762)
bun demo/cf/dev.js

# Скампіляваць вынікі асобна з узроўнямі аптымізацыі Debug і Release
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Спакаваць, аптымізаваць, загрузіць і разгарнуць у Cloudflare Workers, а затым запусціць анлайн-праверку
bun demo/cf/dist.js
```
