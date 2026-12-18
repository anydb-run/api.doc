# hix/gen

Gjeneratori i kodit RPC `hix`, i cili gjeneron automatikisht kodin e shpërndarjes së rrugëtimeve MoonBit dhe stub-et e thirrjeve JS/TS për frontend nga kodi burimor i API-së së serverit.

Skanon ndërfaqet `pub async fn` të MoonBit dhe llojet e të dhënave `#icode._` nën direktorin e përcaktuar, i cakton automatikisht ID numerike të qëndrueshme për funksionet dhe i ruaj në mënyrë të qëndrueshme (duke ruajtur zëvendësuesit e funksioneve të fshira), ndërsa prodhon kodues-dekodues `icode`, përshtatës `RpcHandler` për serverin dhe deklarimet e llojeve për frontend.

Për kohën e ekzekutimit të serverit, shih [hix/core](https://github.com/anydb-run/api/tree/main/hix/core); për përkufizimin e protokollit, shih [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Mënyra e ekzekutimit

Mjeti ekzekutohet vetëm kur ndërtohet për objektivin Native dhe përmes argumenteve të linjës së komandës përcakton direktorin e skanimit dhe rrugën e daljes:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Përshkrimi i argumenteve të zakonshme të linjës së komandës:

- `--api <dir>`: direktorin rrënjë të grupit të API-ve për t'u skanuar; parazgjedhja është `api`
- `--gen <dir>`: direktorin e daljes për kodin e shpërndarjes MoonBit të gjeneruar; parazgjedhja është `gen`
- `--js <dir>`: direktorin e kodit klient JS dhe `.d.ts` të gjeneruar; parazgjedhja është `web/ui`
- `--pkg-prefix <mod/path>`: paraardhësi i plotë i modulit për paketën e grupit të API-ve (e detyrueshme, p.sh. `anydb/api/demo/app/api`)
- `--write-pkg`: detyron mbishkrimin e `<gen>/moon.pkg` (parazgjedhurisht krijohet vetëm kur ky skedar nuk ekziston)
- `-h` / `--help`: shfaq udhëzimet për përdorimin e linjës së komandës

## Konventat e skanimit dhe produktet e gjeneruara

### Rolimet e argumenteve të njohura

Gjeneratori, në bazë të llojeve të argumenteve të `pub async fn`, injekton automatikisht kontekstin e kohës së ekzekutimit ose dekodon argumentet e hyrjes:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: injekton kontekstin e kërkesës dhe dorezuesit për shkrim të kokave/Cookie-ve të përgjigjes (kur deklarohet `SetCookie` ose `SetHeader`, shënon automatikisht `writes_head: true`)
- `@core.StreamTx[T]`: shënon funksionin si përfundim rrjedhës (`is_stream: true`) dhe e mbështjell dërguesin rrjedhës
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: injekton sipas nevojës nxjerrës asinkronë dhe gjeneron lidhjet përkatëse të autentifikimit ose të kodit të kontrollit në frontend
- Argumentet e tjera të zakonshme: trajtohen si argumente hyrëse të linjës së komandës dhe gjenerohet dekoduesi përkatës `icode`

### Përshkrimi i skedarëve të gjeneruar

- `<api>/<group>/*.icode.mbt`: gjeneron kodues-dekodues për llojet e shënuara me `#icode._` në kodin burimor të API-së
- `<gen>/func.mbt`: ruan në mënyrë të qëndrueshme hartëzimin e konstanteve `FUNC_<GROUP>_<FUNC>` dhe komentet zëvendësuese historike `// removed: ...`
- `<gen>/<group>.mbt` dhe `<gen>/<group>.icode.mbt`: implementimi i `RpcHandler`, konstruktori i shërbimit dhe dekoduesi me shumë argumente për çdo grup
- `<gen>/mount.mbt` dhe `<gen>/moon.pkg`: funksioni `mount` që monton me një klikim të gjitha rrugëtimet `PUT /<group>`, si dhe lista e varësive të paketës
- `<js>/<Group>.hix/api.js` dhe `api.d.ts`: dalja e frontend-it sipas grupeve për kodimin/dekodimin `icode` dhe ndërfaqet e thirrjeve
