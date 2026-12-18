# hix/gen

Çêkerê kodê yê RPC-yê `hix`; ji koda çavkaniyê ya API-ya aliyê serverê re bi awayekî xweber kodê belavkirina rêyên MoonBit û stêrkên bangkirinê yên JS/TS yên aliyê pêş ve diafirîne.

Interfaceyên `pub async fn` yên MoonBit û cureyên daneyan ên `#icode._` di bin peldanka diyarkirî de vedikole, bi awayekî xweber ID-ên hejmarî yên stabîl veqetîne û diparêze (cihên fonksiyonên jêbirî dihêle), herwiha enkoder-dekoderê `icode`, adaptera `RpcHandler` ya aliyê serverê û daxuyaniyên cureyên aliyê pêş ve hilberîne.

Ji bo dema xebitandina aliyê serverê binêre [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), ji bo pênaseya protokolê binêre [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Awayê xebitandinê

Ev amûr tenê li ser armancên Native tê avakirin û xebitandin; bi parametreyên komutê peldanka skankirinê û rêya derxistinê tê diyarkirin:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Şîroveya parametreyên komutê yên gelemperî:

- `--api <dir>`: Peldanka kokê ya komên API-yan ku dê bên skankirin; bingehîn `api` ye
- `--gen <dir>`: Peldanka derxistinê ya koda belavkirina MoonBit; bingehîn `gen` ye
- `--js <dir>`: Peldanka koda clientê ya JS û `.d.ts`; bingehîn `web/ui` ye
- `--pkg-prefix <mod/path>`: Prefîxa modûlê ya temam a pakêta komê ya API-yan (pêwîst e, wekî mînak `anydb/api/demo/app/api`)
- `--write-pkg`: `<gen>/moon.pkg` bi zorê ji nû ve binivîse (bi xweber tenê dema ev dosye tune be tê afirandin)
- `-h` / `--help`: Rêberiya bikaranîna komutê çap bike

## Peyvên skankirinê û hilber

### Rolên parametreyên ku tên naskirin

Çêker li gorî cureyên parametreyên `pub async fn` bi xweber konteksta dema xebitandinê têxistê an parametreyên ser xetê dekode dike:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: Konteksta daxwazê û desthilatên nivîsandina sernav/Cookie-ya bersivê têxistê (dema `SetCookie` an `SetHeader` tê ragihandin, bi xweber `writes_head: true` tê nîşankirin)
- `@core.StreamTx[T]`: Fonksiyonê wekî xaleke xêzî nîşan dike (`is_stream: true`) û şandera xêzî dorpêç dike
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: Li gorî pêdiviyê ekstraktorên asînkron têxistê û girêdanên nasnameyê an kodê piştrastkirinê yên aliyê pêş ve diafirîne
- Parametreyên din ên asayî: Wekî parametreyên têketinê yên ser xetê tên rêvebirin û dekoderê `icode` yê têkildar tê afirandin

### Şîroveya dosyeyên hatine afirandin

- `<api>/<group>/*.icode.mbt`: Ji bo cureyên ku di koda çavkaniyê ya API-yan de bi `#icode._` hatine nîşankirin enkoder-dekoder diafirîne
- `<gen>/func.mbt`: Nexşeya sabîtên `FUNC_<GROUP>_<FUNC>` û şîroveyên cihgir ên dîrokî yên `// removed: ...` diparêze
- `<gen>/<group>.mbt` û `<gen>/<group>.icode.mbt`: Pêkanîna `RpcHandler`, avakerê servisê û dekoderê parametreyên pirjimar ên her komê
- `<gen>/mount.mbt` û `<gen>/moon.pkg`: Fonksiyona `mount` ku hemû rêyên `PUT /<group>` bi yek gavê girêdide û lîsteya girêdayiyên pakêtê
- `<js>/<Group>.hix/api.js` û `api.d.ts`: Enkoder-dekoderê `icode` yê aliyê pêş û interfaceyên bangkirinê ku li gorî komê tên derxistin
