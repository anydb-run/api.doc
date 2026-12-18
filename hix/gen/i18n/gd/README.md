# hix/gen

`hix` Gineadair còd RPC, a ghineas còd sgaoilidh-rathaid MoonBit is stàlaidhean gairm JS/TS airson an neach-dèiligidh gu fèin-obrachail bho thùs-còd API an fhrithealaiche.

Sgrùdaidh e eadar-aghaidhean `pub async fn` MoonBit agus seòrsaichean dàta `#icode._` san roinn air a shònrachadh, agus cuiridh e IDan gnìomh àireamhach seasmhach air dòigh is glèidhidh e iad gu maireannach (a' gleidheadh àiteachan-falaichte airson gnìomhan a chaidh a sguabadh às). Aig an aon àm, cruthaichidh e deànaichean `icode`, atharrachair `RpcHandler` airson an fhrithealaiche agus dearbhaidhean seòrsa airson an neach-dèiligidh.

Faic an t-àm-frithealaidh air [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), is mìneachadh a' phròtacail air [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Dòigh obrachaidh

Cha ruith an t-uidheam seo ach nuair a thèid a thogail airson amas Native, agus thèid an roinn sgrùdaidh is an t-slighe toraidh a shònrachadh tro pharamadairean ìre-riaghailt:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Mìneachadh air na prìomh pharamadairean ìre-riaghailt:

- `--api <dir>`: prìomh roinn airson buidhnean API a sgrùdadh; `api` mar àbhaist
- `--gen <dir>`: roinn toraidh airson còd sgaoilidh MoonBit a ghineadh; `gen` mar àbhaist
- `--js <dir>`: roinn airson còd neach-dèiligidh JS agus `.d.ts` a ghineadh; `web/ui` mar àbhaist
- `--pkg-prefix <mod/path>`: ro-lèine iomlan a' mhòidil airson buidheann phacaid API (feumail; m.e. `anydb/api/demo/app/api`)
- `--write-pkg`: cuir `<gen>/moon.pkg` an àite gu dearbh (mar àbhaist, chan eil e air a chruthachadh ach nuair nach eil am faidhle ann)
- `-h` / `--help`: cuir fiosrachadh mu chleachdadh na h-ìre-riaghailt an cèill

## Conbhentionan sgrùdaidh is toraidhean

### Rolaidhean pharamadairean aithnichte

A rèir seòrsa pharamadairean `pub async fn`, cuiridh an gineadair cuairt-beatha an t-àm-frithealaidh a-steach gu fèin-obrachail no deànaichidh e paramadairean loidhne:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: cuir cuairt-beatha an iarrtais is làimhsealaichean sgrìobhaidh airson ceann-lìn/Cookie an fhreagairt a-steach (ma thathar a' cur `SetCookie` no `SetHeader` an comharrach, comharraichidh e `writes_head: true` gu fèin-obrachail)
- `@core.StreamTx[T]`: comharraich an gnìomh mar chrìoch srutha (`is_stream: true`) is cuir cuiridheachd srutha timcheall air
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: cuir luchd-tarraing asynchrònach a-steach a rèir feumalachd is cruthaich ceangal neach-dèiligidh co-fhreagarrach airson dearbhadh no còd dearbhaidh
- Paramadairean àbhaisteach eile: làimhsich mar pharamadairean a-steach loidhne is cruthaich deànaiche `icode` co-fhreagarrach

### Mìneachadh air faidhlichean a ghintear

- `<api>/<group>/*.icode.mbt`: cruthaich deànaichean airson nan seòrsaichean air an comharrachadh le `#icode._` ann an tùs-còd an API
- `<gen>/func.mbt`: glèidh mapadh chomharran `FUNC_<GROUP>_<FUNC>` gu maireannach is beachdan àite-falaichte eachdraidheil `// removed: ...`
- `<gen>/<group>.mbt` is `<gen>/<group>.icode.mbt`: giùlan `RpcHandler`, togadaichean seirbheis is deànaichean ioma-pharamadair airson gach buidheann
- `<gen>/mount.mbt` is `<gen>/moon.pkg`: gnìomh `mount` a chuireas a-steach a h-uile rathad `PUT /<group>` le aon chleas, is liosta eisimeileachdan a' phacaid
- `<js>/<Group>.hix/api.js` is `api.d.ts`: deànaichean `icode` is eadar-aghaidhean gairm airson an neach-dèiligidh, air an cur a-mach a rèir buidhne
