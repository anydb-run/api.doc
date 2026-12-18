# demo/cf

Mfano wa backend unaoendesha RPC ya binary na kiolesura cha captcha kwenye Cloudflare Workers Wasm-GC kwa kutegemea [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), huku ukigundua nodi za PostgreSQL na Valkey kupitia `cloudflare:sockets` (hauwekeshi faili tuli).

Maombi yanayobadilika huingia katika koreti za MoonBit kupitia daraja la kurudisha lisilo la JSPI, hivyo kutekeleza urejeshaji wa biashara na ubadilishaji kwenye kosa wa nodi nyingi kama vile ingizo la asili.

Kwa kupanga pamoja frontend (kama vile `Captcha.hix`), zindua `bun dev` kwenye `~/rs/any/webc` na utumie pamoja na `bun demo/cf/dev.js` inayosikiliza chaguo-msingi kwenye bandari `18762`.

## Muundo na Kutumia Tena

- Maktaba ya uendeshaji wa uchunguzi wa malengo mbalimbali [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): hujumuisha uchanganuzi wa `PG_URL` na `VK_URL` pamoja na mantiki ya uchunguzi wa nodi nyingi, inayotumika pamoja na mfano huu na [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Kijengezi cha ingizo [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): wakati wa uanzishaji wa moduli, hurekodi `@cf_sock.init_cf_sockets()`, `@demo_db.register()` na kiundaji cha urekebishaji, na hutoa `cf_on` na `http_start` kwa mwenyeji
- Ingizo la daraja la soketi [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): huunganisha `cloudflare:sockets` juu ya msingi wa daraja la HTTP tupu, huku [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) ikirusha maombi moja kwa moja kwenye tabaka la daraja
- Skripti za pamoja na msaada wa majaribio: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) hushughulikia unukuu na utenganishaji wa fremu za binary pamoja na uchanganuzi wa vitambulisho vya vitendaji, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) hujenga direktori ya uendeshaji ya `workerd`, [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) hutoa huduma ya uigaji wa ndani

## Uboreshaji wa Utendaji na Ukubwa

- Maagizo ya SIMD128 yaliyomo ndani: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) hawasha [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) kwa malengo ya `wasm` na `wasm-gc`, na kutumia maagizo ya vekta ya `@simd` kuharakisha utafutaji wa baiti kwenye kiolezo
- Mipangilio ya pamoja ya uboreshaji: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) na [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) hushughulikia seti ya vipengele vinavyoendelezwa na Cloudflare Workers, na vinavumishwa kwa chaguo-msingi na [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) na [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js)
- Upunguzaji wa toleo la kutolewa na usawazishaji wa uchunguzi: Ujenzi wa Release hawasha `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` na `--strip-*` ili kuondoa sehemu za uchunguzi; ujenzi wa Debug hutumia `-O1 -g` ili kuhifadhi alama za uchunguzi, na skripti hutoa uwezo wa kushindilia kiwango cha uboreshaji kwa `--opt`
- Uboreshaji wa mfululizo wakati wa ulinganishaji: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) hawasha `use-js-builtin-string` na `imported-string-constants`, na kwa kushirikiana na `wasm_esm_integration_builtins` hupunguza ukubwa wa daraja la mfululizo

## Maelezo ya Usanidi

- Jina la Worker lengwa: toa `CF_NAME` katika `demo/cf/conf/cf/CF.js` ya ndani, au ubadilishe kwa kutumia badilisho la mazingira `CF_WORKER_NAME`; ikiwa haijaundwa, inarudi kwenye [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Taarifa za uthibitisho vya vyanzo: toa `CF_TOKEN` na `CF_ID` katika `~/.config/token/cf.js`
- Uchunguzi wa hifadhidata na kachia: katika `demo/cf/conf/cf/env.js` au vigezo vya mazingira, weka `PG_URL` na `VK_URL`; nodi nyingi za ulinganisho zitenganishe kwa alama ya komuta ya Kiingereza, [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) itazitambua kama `secret_text` na kuzipakia kwa muungano

```sh
# Mfano wa mstari wa muunganisho wa nodi nyingi
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Uendeshaji na uwekaji

```sh
# Izindua majaribio ya mwanzo hadi mwisho yanayofikia demo/native na demo/cf (kuthibitisha SIMD128, RPC, captcha na ubadilishaji kwenye kosa)
bun test ./demo/test.js

# Zindua huduma ya maendeleo ya workerd ya ndani (husikiliza chaguo-msingi kwenye http://127.0.0.1:18762)
bun demo/cf/dev.js

# Tafsiri bidhaa kwa viwango tofauti vya uboreshaji vya Debug na Release
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Panga kwa uboreshaji, upakie na uweke kwenye Cloudflare Workers, kisha fanya uthibitishaji mtandaoni
bun demo/cf/dist.js
```
