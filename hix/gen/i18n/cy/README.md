# hix/gen

`hix` peiriannydd cod RPC sy'n cynhyrchu'n awtomatig god dosbarthu llwybrau MoonBit a phylau galw JS/TS y blaen o ffynhonnell API'r gweinyddir.

Sganio rhyngwynebau `pub async fn` a mathau data `#icode._` MoonBit o dan y cyfeiriadur penodol, neilltuo ac arbed yn dalidi ID swyddogaethau rhifol sefydlog (gan gadw lleoedd ar gyfer swyddogaethau a ddilewyd), a chynhyrchu dechodyddion a chyfnewidyddion `icode`, addasyddion `RpcHandler` y gweinyddir a datganiadau mathau y blaen.

Ar gyfer amser rhedeg y gweinyddir, gweler [hix/core](https://github.com/anydb-run/api/tree/main/hix/core); am ddiffiniad y protocol, gweler [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Ffordd o redeg

Mae'r offeryn hwn yn gweithredu dim ond wrth lunio i'r targed Native, gan ddefnyddio paramedrau'r llinell orchymyn i nodi'r cyfeiriadur sganio a'r llwybr allbwn:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Esboniad o'r paramedrau llinell orchymyn mewn defnydd cyffredin:

- `--api <dir>`: y cyfeiriadur gwreiddiol grŵp API i'w sganio, yn ddiofyn `api`
- `--gen <dir>`: y cyfeiriadur allbwn ar gyfer cod dosbarthu MoonBit a gynhyrchir, yn ddiofyn `gen`
- `--js <dir>`: y cyfeiriadur ar gyfer cod cleient JS a `.d.ts` a gynhyrchir, yn ddiofyn `web/ui`
- `--pkg-prefix <mod/path>`: rhagflaenydd y modiwl cyflawn ar gyfer pecyn grŵp API (rhaid ei lenwi, er enghraifft `anydb/api/demo/app/api`)
- `--write-pkg`: gorfodi drosysgrifennu `<gen>/moon.pkg` (yn ddiofyn, dim ond pan nad yw'r ffeil honno'n bodoli y'i crëir)
- `-h` / `--help`: printio esboniad o ddefnydd y llinell orchymyn

## Confensiynau sganio a'r cynnyrch

### Rôl y paramedrau a adnabyddir

Mae'r peiriannydd yn mewnosod y cyd-destun amser rhedeg neu'n dadgodio paramedrau ar y llinell yn awtomatig yn ôl mathau paramedrau `pub async fn`:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: mewnosod cyd-destun y gofyniad a delwyr i ysgrifennu penodion/Cookies ymateb (pan ddatganir `SetCookie` neu `SetHeader`, nodir yn awtomatig `writes_head: true`)
- `@core.StreamTx[T]`: nodi'r swyddogaeth fel pwynt terfyn llif (`is_stream: true`) a phacio'r anfonwr llif
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: mewnosod echdynnyddion asincronos yn ôl angen a chynhyrchu'r cysylltiad dilysu neu god cadarnhad cyfatebol ar y blaen
- Paramedrau arferol eraill: cael eu trin fel paramedrau mewn i'r llinell a chynhyrchu'r dadgyddewnydd `icode` cyfatebol

### Esboniad o'r ffeiliau a gynhyrchir

- `<api>/<group>/*.icode.mbt`: cynhyrchu dechodyddion a chyfnewidyddion ar gyfer y mathau a nodwyd â `#icode._` yn cod ffynhonnell yr API
- `<gen>/func.mbt`: arbed yn dalidi'r mapio cysonion `FUNC_<GROUP>_<FUNC>` a'r sylwadau lleoedd hanesyddol `// removed: ...`
- `<gen>/<group>.mbt` a `<gen>/<group>.icode.mbt`: gweithrediadau `RpcHandler`, adeiladwyr gwasanaeth a dadgyddewnyddion aml-baramedr ar gyfer pob grŵp
- `<gen>/mount.mbt` a `<gen>/moon.pkg`: y ffwythiant `mount` sy'n mowntio pob llwybr `PUT /<group>` mewn un cam, ynghyd â rhestr ddibyniaethau'r pecyn
- `<js>/<Group>.hix/api.js` a `api.d.ts`: allbwn ar y blaen ar gyfer pob grŵp, gan gynnwys dechodyddion a chyfnewidyddion `icode` a rhyngwynebau galw
