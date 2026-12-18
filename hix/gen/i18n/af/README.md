# hix/gen

Die `hix`-RPC-kodegenerator genereer outomaties MoonBit-routeverdelingskode en front-end JS/TS-oproeppale vanuit die bediener se API-bronkode.

Skandeer die MoonBit-interfaces `pub async fn` en datatipes `#icode._` in die gespesifiseerde gids, ken outomaties stabiele digitale funksie-ID's toe en hou dit volhoubaar (terwyl plekhouers vir reeds verwyderde funksies behoue word), en lewer ook `icode`-kodeer-/dekodeerders, `RpcHandler`-aanpassers vir die bediener en tipeverklarings vir die front-end.

Vir die bediener se tydraamwerk, sien [hix/core](https://github.com/anydb-run/api/tree/main/hix/core); vir die protokoldefinisies, sien [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Bedieningsmetode

Hierdie hulpmiddel kan slegs vir die Native-teiken gebou en uitgevoer word; spesifiseer die skandeergids en uitvoergids deur middel van opdragreëlparameters:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Uitleg van algemene opdragreëlparameters:

- `--api <dir>`: Die hoofgids van die API-groepe wat geskandeer moet word; die verstekwaarde is `api`
- `--gen <dir>`: Die uitvoergids vir die gegenereerde MoonBit-verdelingskode; die verstekwaarde is `gen`
- `--js <dir>`: Die gids vir die gegenereerde JS- en `.d.ts`-kliëntkode; die verstekwaarde is `web/ui`
- `--pkg-prefix <mod/path>`: Die volledige modulêre voorvoegsel van die API-groep (verplig, byvoorbeeld `anydb/api/demo/app/api`)
- `--write-pkg`: Oorskryf `<gen>/moon.pkg` met geweld (standaard word dit slegs geskep indien die lêer nie bestaan nie)
- `-h` / `--help`: Druk die opdragreëlgebruikswyse af

## Skandeerkonvensies en produkte

### Herkenning van parameterrolle

Die generator spuit outomaties die tydraamwerk-konteks in of dekodeer aanlynparameters volgens die parametertipes van `pub async fn`:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: Spuit die versoekkonteks en die skryfhandvatsels vir responskoppe/Cookie's in (die merking `writes_head: true` word outomaties toegepas wanneer `SetCookie` of `SetHeader` verklaar word)
- `@core.StreamTx[T]`: Merk die funksie as 'n stroompunt (`is_stream: true`) en verpak die stroomafsender
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: Spuit asynchrone ekstrakters in soos vereis en genereer die ooreenstemmende front-end-outentifikasie- of kaptasiekode-bindings
- Oorblywende gewone parameters: Word as aanlyn invoerparameters behandel en genereer die ooreenstemmende `icode`-dekodeerders

### Uitleg van gegenereerde lêers

- `<api>/<group>/*.icode.mbt`: Genereer kodeer-/dekodeerders vir die tipes wat in die API-bronkode met `#icode._` gemerk is
- `<gen>/func.mbt`: Hou die konstantemappings `FUNC_<GROUP>_<FUNC>` en historiese plekhouerkommentaar `// removed: ...` volhoubaar
- `<gen>/<group>.mbt` en `<gen>/<group>.icode.mbt`: Bevat die `RpcHandler`-implementasies, dienskonstrueerders en meervoudige-parameterdekodeerders vir elke groep
- `<gen>/mount.mbt` en `<gen>/moon.pkg`: Bevat die `mount`-funksie wat alle `PUT /<group>`-routings met een klik koppel, asook die pakketafhanklikheidslys
- `<js>/<Group>.hix/api.js` en `api.d.ts`: Bevat die front-end `icode`-kodeer-/dekodeerders en oproepinterfaces, uitgevoer per groep
