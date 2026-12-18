# hix/gen

`hix` RPC-kóðagerðartæki sem sjálfkrafa framleiðir MoonBit-rásadreifingarkóða og JS/TS-kallstauri fyrir framendann út frá API-kóðagrunni þjónsins.

Leitast í tiltekinni möppu að MoonBit-`pub async fn`-viðmótum og `#icode._`-gagnategundum, sjálfkrafa úthlutað og varðveitt stöðugan stafrænan fallauðkenni (og halda staðgenglum fyrir eytt föll), framleiði að auki `icode`-kóðara og -afkóðara, `RpcHandler`-aðlögunarforrit fyrir þjóninn og tegundayfirlýsingar fyrir framendann.

Keyrsluþjónninn er að finna í [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) og samskiptareglan er skilgreind í [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Keyrsluhættir

Þetta tæki er aðeins byggt og keyrt á Native-markmiði, með færibreytum í skipanalínunni til að tilgreina skráningarmöppu og úttaksslóð:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Yfirlit yfir algengar færibreytur í skipanalínunni:

- `--api <dir>`: Rótmappa API-hópsins sem á að skána, sjálfgefið `api`
- `--gen <dir>`: Úttaksmappa fyrir framleiddan MoonBit-rásadreifingarkóða, sjálfgefið `gen`
- `--js <dir>`: Mappa fyrir framleiddan JS- og `.d.ts`-viðmótaskóða, sjálfgefið `web/ui`
- `--pkg-prefix <mod/path>`: Fullt modúlaforskeyti API-hópsins (krafist, til dæmis `anydb/api/demo/app/api`)
- `--write-pkg`: Yfirskrifa `<gen>/moon.pkg` með valdi (sjálfgefið er aðeins að búa það til ef skráin er ekki til)
- `-h` / `--help`: Birta notkunarskilmál skipanalínunnar

## Skilyrði skánings og úttak

### Greining á hlutverki færibreyta

Kóðagerðartækið setur sjálfkrafa inn keyrsluumsögn eða afkóðar inntaksfæribreytur eftir tegundum færibreytna í `pub async fn`:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: Setur inn beiðni-umsögn og handföng fyrir skriftu svarefna/Cookie (þegar `SetCookie` eða `SetHeader` er tilkynnt er `writes_head: true` merkt sjálfkrafa)
- `@core.StreamTx[T]`: Merkir fallið sem streymisendapunkt (`is_stream: true`) og vefur streymissenda í kringum það
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: Setur inn ósamhliða útdráttaraðila eftir þörfum og framleiddir samsvarandi auðkenningu eða staðfestingarkóða fyrir framendann
- Aðrar venjulegar færibreytur: Meðhöndlaðar sem inntaksfæribreytur á netinu og framleidd samsvarandi `icode`-afkóðari

### Lýsing á framleiddum skrám

- `<api>/<group>/*.icode.mbt`: Framleidd kóðarar og afkóðarar fyrir tegundir merktar `#icode._` í API-kóðagrunninum
- `<gen>/func.mbt`: Varðveittir fastatengsl `FUNC_<GROUP>_<FUNC>` og sögulegar staðgengilsmarkeringar á formi `// removed: ...`
- `<gen>/<group>.mbt` og `<gen>/<group>.icode.mbt`: `RpcHandler`-útfærslur, þjónustubyggjendur og margsíða afkóðarar fyrir hvern hóp
- `<gen>/mount.mbt` og `<gen>/moon.pkg`: `mount`-fall sem setur allar `PUT /<group>`-rásir upp í einu og listi yfir pakkaháðsatriði
- `<js>/<Group>.hix/api.js` og `api.d.ts`: Framenda-`icode`-kóðarar og -afkóðarar samtengt viðmót, framleidd eftir hópum
