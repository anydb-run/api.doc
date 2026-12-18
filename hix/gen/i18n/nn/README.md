# hix/gen

`hix`-RPC-kodegenerator som automatisk genererer MoonBit-rutefordelingskode og JS/TS-kallstubbar for frontend ut frå API-kjeldekoden på tenarsida.

Skannar MoonBit-interface med `pub async fn` og datatypar med `#icode._` i den oppgjevne katalogen, tildeler og lagrar stabile numeriske funksjons-ID-ar automatisk (med plasshaldarar for sletta funksjonar), og lagar samstundes `icode`-kodarar og -avkodarar, tenarsideadapter for `RpcHandler` og typeerklæringar for frontend.

Sjå [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) for køyretida på tenarsida og [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) for protokolldefinisjonane.

## Køyremåte

Verktøyet blir berre bygd og køyrt for Native-målet. Skanningskatalogen og utdatastiane oppgjevst via kommandolinjeparametrar:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Vanlege kommandolinjeparametrar:

- `--api <dir>`: Rotkatalogen for API-gruppene som skal skannast. Standard er `api`
- `--gen <dir>`: Katalogen for den genererte MoonBit-rutefordelingskoden. Standard er `gen`
- `--js <dir>`: Katalogen for den genererte JS-koden og `.d.ts`-filene for klienten. Standard er `web/ui`
- `--pkg-prefix <mod/path>`: Det fullstendige modulprefikset for API-gruppepakken (obligatorisk, til dømes `anydb/api/demo/app/api`)
- `--write-pkg`: Tving fram overskriving av `<gen>/moon.pkg` (standard er å opprette han berre dersom han ikkje finst)
- `-h` / `--help`: Vis informasjon om kommandolinjebruk

## Konvensjonar for skanning og genererte filer

### Identifiserte parameterrollar

Generatoren injiserer køyretidskontekst eller avkodar nettverksparametrar automatisk basert på parametertypane i `pub async fn`:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: Injiserer førespurnadskontekst og handtakar for skriving av responshovud/Cookie (merking av `SetCookie` eller `SetHeader` markerer automatisk `writes_head: true`)
- `@core.StreamTx[T]`: Markerer funksjonen som ein strøymepunkt (`is_stream: true`) og pakkar inn ein strømesendar
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: Injiserer asynkrone ekstraktorar ved behov og genererer tilsvarande autentiserings- eller captcha-tilknytingar for frontend
- Resten av vanlege parametrar: Behandlast som nettverksinndata og det blir generert ein tilsvarande `icode`-avkodar

### Informasjon om dei genererte filene

- `<api>/<group>/*.icode.mbt`: Genererer kodarar og avkodarar for typar med `#icode._` i API-kjeldekoden
- `<gen>/func.mbt`: Lagrar konstantkartlegginga `FUNC_<GROUP>_<FUNC>` og historiske plasshaldarkommentarar i forma `// removed: ...`
- `<gen>/<group>.mbt` og `<gen>/<group>.icode.mbt`: `RpcHandler`-implementasjonar, tenestekonstruktorar og avkodarar for fleire parametrar for kvar gruppe
- `<gen>/mount.mbt` og `<gen>/moon.pkg`: `mount`-funksjonen som monterer alle `PUT /<group>`-rutene med eitt kommando, samt ei liste over pakkeavhengnader
- `<js>/<Group>.hix/api.js` og `api.d.ts`: Frontendgrensesnitt for `icode`-koding, -avkoding og kall, organiserte per gruppe
