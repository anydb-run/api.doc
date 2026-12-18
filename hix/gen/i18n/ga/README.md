# hix/gen

Gineadóir cód RPC `hix` a ghineann go huathoibríoch cód dáileacháin rúitíní MoonBit agus stobhacha glao JS/TS don tosach ó fhoinsechód API an fhreastalaí.

Scánann sé comhéadain `pub async fn` MoonBit agus cineálacha sonraí `#icode._` sa treoirlinn shonraithe, agus saineann agus choinníonn sé ID feidhmeanna uimhriúla seasta go buan (áiteanna coinní do fheidhmeanna scriosta á gcoinní); ag an am céanna, cruthaíonn sé códóir/díchódóir `icode`, oiriúnaitheoir `RpcHandler` don fhreastalaí agus ráitis cineáil don tosach.

Féach [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) le haghaidh an rúnaimseara an fhreastalaí, agus [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) le haghaidh sainmhínithe an phrotacail.

## Modhanna rúnaithe

Ní ritear an uirlis ach nuair a thagraítear don sprioc Native; sainíonn na paraiméadair líne-ordaithe an treoirlinn scáinithe agus an treoirlinn aschuir:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Cur síos ar na paraiméadair líne-ordaithe is coitianta:

- `--api <dir>`: treoirlinn bhunaidh do ghrúpaí API le scánadh; `api` mar réamhshocrú
- `--gen <dir>`: treoirlinn aschuir do chód dáileacháin MoonBit a ghintear; `gen` mar réamhshocrú
- `--js <dir>`: treoirlinn do chód cliant JS agus `.d.ts` a ghintear; `web/ui` mar réamhshocrú
- `--pkg-prefix <mod/path>`: réimír iomlán modúil phacáiste an ghrúpa API (riachtanach, mar shampla `anydb/api/demo/app/api`)
- `--write-pkg`: forchur géar ar `<gen>/moon.pkg` (sa réamhshocrú, cruthaítear é ach amháin mura bhfuil an comhad ann cheana)
- `-h` / `--help`: priontaíonn sé an treoir úsáide don líne-ordú

## Conbhinsiúin scáinithe agus torthaí

### Róil aithnaithe do pharaiméadair

Bunaithe ar chineálacha na bparaiméadar de chuid `pub async fn`, cuireann an gineadóir comhthéacs rúnaimseara isteach go huathoibríoch nó dhíchódú paraiméadair líne:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: cuireann sé comhthéacs an iarratais isteach, chomh maith le cluaiseanna scríbe do cheannteidil an fhreagartha/Cookie (nuair a dhéantar ráiteas ar `SetCookie` nó `SetHeader`, comharthaítear `writes_head: true` go huathoibríoch)
- `@core.StreamTx[T]`: comharthaíonn sé an fheidhm mar chríochphointe sruthaithe (`is_stream: true`) agus cuimsíonn sé seoltóir sruthaithe
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: cuireann sé tarraintithe asionra isteach de réir mar is gá agus gineann sé naisc chomhfhreagracha do fhíordheimhniú nó do chód deimhniúcháin ar an tosach
- Paraiméadair ghnáth eile: déantar iad a láimhseáil mar ionchuir líne agus gineann sé díchódóir `icode` comhfhreagrach

### Cur síos ar na comhaid a ghintear

- `<api>/<group>/*.icode.mbt`: gineann sé códóirí/díchódóirí do na cineálacha arna marcáil le `#icode._` i bhfoinsechód an API
- `<gen>/func.mbt`: coinníonn sé go buan mapálacha tairisigh `FUNC_<GROUP>_<FUNC>` agus nótaí áite coinní stairiúla `// removed: ...`
- `<gen>/<group>.mbt` agus `<gen>/<group>.icode.mbt`: cur síos `RpcHandler`, tógálaithe seirbhíse agus díchódóirí ilpharaiméadair do gach grúpa
- `<gen>/mount.mbt` agus `<gen>/moon.pkg`: fheidhm `mount` a chuireann gach rúitín `PUT /<group>` le chéile le hiontráil amháin, mar aon le liosta spleáchas an phacáiste
- `<js>/<Group>.hix/api.js` agus `api.d.ts`: aschur grúpa ar leith do chódú/díchódú `icode` an tosaigh agus do chomhéadain ghlao
