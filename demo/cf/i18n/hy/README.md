# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core)-ի հիման վրա Cloudflare Workers Wasm-GC-ում գործարկվող բինար RPC և կապչուկի ինտերֆեյսներ ունեցող հետնաբաժնային օրինակ, որ `cloudflare:sockets`-ի միջոցով հայտնաբերում է PostgreSQL և Valkey հանգույցներ (ստատիկ ֆայլեր չի հոստավորում)։

Դինամիկ հարցումները ոչ JSPI կանչի կամուրջով մտնում են MoonBit կորուտ՝ ապահովելով բնիկ մուտքի հետ համապատասխան գործարար երթուղում և բազմահանգույց խափանման անցում։

Նախաբաժնի համատեղ թեստավորման համար (օրինակ՝ `Captcha.hix`) `~/rs/any/webc`-ում գործարկեք `bun dev`՝ օգտագործելով լռելյայն `18762` պորտում լսող `bun demo/cf/dev.js`-ը։

## Արխիտեկտուրա և վերօգտագործում

- Թիրախային հայտնաբերման հարմարեցման գրադարան [demo/db](https://github.com/anydb-run/api/tree/main/demo/db)․ փաթեթավորում է `PG_URL`-ի և `VK_URL`-ի վերլուծումը, ինչպես նաև բազմահանգույց հայտնաբերման տրամաբանությունը՝ այն տրամադրելով այս օրինակին և [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) համատեղ կանչի համար։
- Մուտքային կպչուն միացում [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt)․ մոդուլի սկզբնավորման ժամանակ գրանցում է `@cf_sock.init_cf_sockets()`-ը, `@demo_db.register()`-ը և երթուղման գործարանը, ինչպես նաև հյուրընկալողին արտահանում է `cf_on`-ը և `http_start`-ը։
- Սոկետային կամուրջի մուտք [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js). զուտ HTTP կամուրջի հիման վրա կցում է `cloudflare:sockets`-ը, իսկ [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js)-ն ուղղակիորեն վերածրագրում է հարցումները կամուրջային շերտին
- Հանրային սկրիպտներ և թեստային օժանդակ միջոցներ․ [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) պատասխանատու է բինար շրջանակների կոդավորման-վերծանման և ֆունկցիաների նույնականացման համար, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) կազմում է `workerd`-ի գործարկման նկարագիրը, իսկ [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) տրամադրում է տեղային մոդելավորված ծառայություն։

## Արդյունավետության և ծավալի օպտիմալացում

- Ներկառուցված SIMD128 հրահանգներ․ [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) `wasm` և `wasm-gc` թիրախների համար ակտիվացնում է [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm)՝ `@simd` վեկտորային հրահանգների միջոցով արագացնելով բուֆերի բայթերի որոնումը։
- Միասնական օպտիմալացման նախադրյալներ․ [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) և [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) պահպանում են Cloudflare Workers-ի աջակցվող հնարավորությունների հավաքածուն, իսկ [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) և [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) դրանք լռելյայն ակտիվացնում են։
- Թողարկման կրճատում և աշխատանքի ընթացքում ստուգման հավասարակշռություն․ Release կառուցման ժամանակ ակտիվացվում են `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` և `--strip-*`՝ աշխատանքի ընթացքում ստուգման հատվածները հեռացնելու համար; Debug կառուցման ժամանակ օգտագործվում է `-O1 -g`՝ ստուգման նշանները պահպանելու համար, իսկ սկրիպտը թույլ է տալիս `--opt`-ով փոխել օպտիմալացման մակարդակը։
- Կապի փուլում տեքստային շարքերի օպտիմալացում․ [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) ակտիվացնում է `use-js-builtin-string`-ն ու `imported-string-constants`-ը՝ `wasm_esm_integration_builtins`-ի հետ համատեղ նվազեցնելով տեքստային շարքերի կամուրջի ծավալը։

## Կարգավորումների բացատրություն

- Թիրախային Worker-ի անուն․ տեղային `demo/cf/conf/cf/CF.js`-ում արտահանեք `CF_NAME`-ը կամ փոխարինեք այն `CF_WORKER_NAME` միջավայրային փոփոխականով; կարգավորված չլինելու դեպչում կիրառվում է [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)։
- Ինտերֆեյսի հավատարմագրեր․ `~/.config/token/cf.js`-ում արտահանեք `CF_TOKEN`-ն ու `CF_ID`-ն։
- Կարգավորումների և չանգամացման հայտնաբերում․ `demo/cf/conf/cf/env.js`-ում կամ միջավայրի փոփոխականներում սահմանեք `PG_URL`-ը և `VK_URL`-ը․ մի քանի համարժեք հանգույցները բաժանեք անգլերեն միացում նշանով․ [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) կճանաչի դրանք որպես `secret_text` և կբեռնի թղթակցման համար

```sh
# Մի քանի հանգույցների կապի տողի օրինակ
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Գործարկում և տեղակայում

```sh
# Գործարկել demo/native և demo/cf տարբերակները ընդգրկող ծայրից-ծայր թեստեր (ստուգել SIMD128-ը, RPC-ն, կապչուկը և խափանման անցումը)
bun test ./demo/test.js

# Գործարկել տեղային workerd զարգացման ծառայությունը (լռելյայն լսում է http://127.0.0.1:18762 հասցեում)
bun demo/cf/dev.js

# Առանձին կազմել արտադրանքները Debug և Release օպտիմալացման մակարդակներով
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Փաթեթավորել, օպտիմալացնել, բեռնել և տեղակայել Cloudflare Workers-ում, ապա գործարկել առցանց ստուգումը
bun demo/cf/dist.js
```
