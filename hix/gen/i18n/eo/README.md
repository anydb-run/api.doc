# hix/gen

`hix` RPC-kodgenerilo, kiu aŭtomate generas MoonBit-vojo-disponan kodon kaj front-endajn JS/TS-vokstumpojn el la fontkodo de la servera API.

Skanas la MoonBit `pub async fn`-interfacojn kaj `#icode._`-datumtipojn en la indikita katalogo, aŭtomate asignas kaj daŭripigas stabilajn cifrajn funkcio-ID-ojn (konservante lokokupilojn por forigitaj funkcioj), kaj samtempe produktas `icode`-kodigilmalkodigilon, serveran `RpcHandler`-adaptanton kaj front-endajn tipdeklarojn.

Por la servera rultempo vidu [hix/core](https://github.com/anydb-run/api/tree/main/hix/core); por la protokola difino vidu [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Maniero funkciigi

Ĉi tiu ilo konstruiĝas kaj funkcias nur por la Native-celo; per komandliniaj parametroj oni indikas la skanan katalogon kaj la eligan vojon:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Priskribo de oftaj komandliniaj parametroj:

- `--api <dir>`: la radika katalogo de la API-grupoj por skani; defaŭlte `api`
- `--gen <dir>`: la eliga katalogo por la generita MoonBit-dispova kodo; defaŭlte `gen`
- `--js <dir>`: la katalogo por la generita JS-kodo kaj `.d.ts`-klienta kodo; defaŭlte `web/ui`
- `--pkg-prefix <mod/path>`: la kompleta modulprefikso de la API-grupa paketo (deviga, ekzemple `anydb/api/demo/app/api`)
- `--write-pkg`: devige superverku `<gen>/moon.pkg` (defaŭlte ĝi estas kreata nur se la dosiero ne ekzistas)
- `-h` / `--help`: montru informojn pri la uzo de la komandlinio

## Skanaj konvencioj kaj produktoj

### Rekonataj roloj de parametroj

La generilo aŭtomate enigas rultempan kontekston aŭ malkodas retajn parametrojn laŭ la parametraj tipoj de `pub async fn`:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: enigu la petan kontekston kaj la skribotraktantojn por respondaj kapo/Cookie (kiam `SetCookie` aŭ `SetHeader` estas deklarita, aŭtomate markas `writes_head: true`)
- `@core.StreamTx[T]`: marku la funkcion kiel fluigan finpunkton (`is_stream: true`) kaj envolvu ĝin per fluiga sendilo
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: laŭbezone enigu asinkronajn eltirilojn kaj generu la korespondajn front-endajn aŭtentigajn aŭ kontrolkodajn ligojn
- Aliaj ordinaraj parametroj: traktu ilin kiel retajn enirparametrojn kaj generu la korespondajn `icode`-malkodilojn

### Priskribo de generitaj dosieroj

- `<api>/<group>/*.icode.mbt`: generu kodigilojn kaj malkodilojn por la tipoj markitaj per `#icode._` en la API-fontkodo
- `<gen>/func.mbt`: daŭripigu la konstantan mapadon `FUNC_<GROUP>_<FUNC>` kaj la historiajn lokokupilo-komentojn `// removed: ...`
- `<gen>/<group>.mbt` kaj `<gen>/<group>.icode.mbt`: por ĉiu grupo, la implementoj de `RpcHandler`, la konstruiloj de servoj kaj la malkodiloj por pluraj parametroj
- `<gen>/mount.mbt` kaj `<gen>/moon.pkg`: la `mount`-funkcio por unufoje monti ĉiujn vojojn `PUT /<group>` kaj la liston de paketaj dependecoj
- `<js>/<Group>.hix/api.js` kaj `api.d.ts`: la front-endaj `icode`-kodigiloj, malkodiloj kaj vokaj interfacoj eligitaj laŭ grupoj
