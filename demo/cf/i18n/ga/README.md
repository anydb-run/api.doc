# demo/cf

Bunaithe ar [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), sampla cinnlí a rithíonn idirghnóthaigh RPC déthaibhseacha agus idirghnóthaigh captcha ar Cloudflare Workers Wasm-GC, agus a leanann nódanna PostgreSQL agus Valkey trí `cloudflare:sockets` (gan comhaid staitiosta á stórál).

Iarratais dinimiciúla a thagann isteach i gco-oibríochtaí MoonBit trí dhroichead gairim ar ais neamh-JSPI, ag cur custaim ghno atá comhsheasmhach le huafar na bunghné i bhfeidhm in éineacht le hathshocrú faillí idir iolra nód.

Comhghábháil tosaigh (mar `Captcha.hix`): rith `bun dev` i `~/rs/any/webc`, i gcomhgha le `bun demo/cf/dev.js` a léann an port `18762` go bhfolaithe.

## Ailtireacht agus athúsáid

- Leabharlann oiriúnaithe ilsprioc [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): cuimsíonn sí anailís `PG_URL` agus `VK_URL` chomh maith le loighic scanaithe il-nód, agus úsáidtear í ag an sampla seo agus ag [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Glóthach iontrála [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): ar thosú an mhoduile, cláraíonn sé `@cf_sock.init_cf_sockets()`, `@demo_db.register()` agus an tionscal bealaigh, agus eascraíonn sé `cf_on` agus `http_start` chuig an óstach
- Iontráil droichide shocair [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): a nascann `cloudflare:sockets` ar bhonn droichid HTTP íon, agus a chuiríonn [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) iarratais ar leith ar an sraith droichide
- Scriptí comhroinnte agus cúnamh tástála: tá [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) freagrach as díchódiú agus códú frámaí binéaracha agus as anailís ar shainaithnithe feidhme; comhdaighíonn [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) leathán feidhmithe `workerd`; soláthraíonn [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) seirbhísí ionsamhlaithe áitiúla

## Uasghráduithe feidhmíochta agus toirte

- Treoracha SIMD128 comhtháite: cuireann [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) i bhfeidhm do spriocanna `wasm` agus `wasm-gc`, ag cur cuard
- Réamhshocruithe optamaithe aontaithe: coinníonn [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) agus [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) an tacar gnéithe a thacaíonn le Cloudflare Workers, agus cuirtear iad i bhfeidhm go réamhshocraithe ag [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) agus [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js)
- Cothromaíocht idir gearradh foilsithe agus deascadh: i dtógálacha Release, cuirtear `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` agus `--strip-*` i bhfeidhm chun codanna deascáin a bhaint; i dtógálacha Debug, úsáidtear `-O1 -g` chun comharthaí deascáin a choinneáil, agus ligeann an script le `--opt` leibhéil an optamaithe a shárú
- Optamú teaghrán le linn nasctha: i [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg), cuirtear `use-js-builtin-string` agus `imported-string-constants` i bhfeidhm, in éineacht le `wasm_esm_integration_builtins`, chun méid an droichhead teaghrán a laghdú

## Nótaí socruithe

- Ainm an Worker sprioc: easpórtáil `CF_NAME` sa chomhad áitiúil `demo/cf/conf/cf/CF.js`, nó cuir in áit é trí an gcomhathróg thimpeallachta `CF_WORKER_NAME`; mura bhfuil sé socraithe, filltear ar [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Credantáil chomhéadain: easpórtáil `CF_TOKEN` agus `CF_ID` in `~/.config/token/cf.js`
- Tástáil bunachar sonraí agus taisce: Socróigh `PG_URL` agus `VK_URL` in `demo/cf/conf/cf/env.js` nó trí athróga comhchomhairle; scar nódanna cothroma ilghníomhaithe le camóga Béarla. Aithníonn [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) iad mar `secret_text` agus déanann sé uaslódú a nascadh

```sh
# Sampla sreang nascadh ilnód
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Rith agus cur chun feidhme

```sh
# Rith tástáltaí deireadh-ga deireadh a chuireann demo/native agus demo/cf faoi lé (seiceáil SIMD128, RPC, captcha agus athshocrú faillí)
bun test ./demo/test.js

# Tosaigh seirbhís fhorbairt áitiúil workerd (léann http://127.0.0.1:18762 go bhfolaithe)
bun demo/cf/dev.js

# Táirgí a chomhdhlúthú ar leithligh ar leibhéil optamaithe Debug agus Release
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Pacáistiú agus optamú, uaslódáil chuig Cloudflare Workers agus fíoriú beo a rith
bun demo/cf/dist.js
```
