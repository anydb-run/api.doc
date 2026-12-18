# hix/gen

`hix` RPC-kodegenerator som automatisk genererer MoonBit-kode for rutefordeling og JS/TS-stubber for frontend-anrop ut fra kildekoden til server-API-en.

Skanner MoonBit-grensesnittene `pub async fn` og datatypene `#icode._` i den angitte mappen, tildeler og lagrer stabile numeriske funksjons-ID-er (med plassholdere for slettede funksjoner beholdt), og produserer samtidig `icode`-koder/avkoder, en server-side `RpcHandler`-adapter og typeerklæringer for frontend.

Se [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) for serverens kjøretid og [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) for protokolldefinisjonen.

## Kjøremåte

Verktøyet bygges og kjøres kun for Native-målet. Skanningsmappe og utdatingssti angis ved kommandolinjeargumenter:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Vanlige kommandolinjeargumenter:

- `--api <dir>`: Rotmappen for API-gruppene som skal skannes. Standard: `api`
- `--gen <dir>`: Utdatamappen for den genererte MoonBit-rutefordelingskoden. Standard: `gen`
- `--js <dir>`: Mappen for den genererte JS- og `.d.ts`-klientkoden. Standard: `web/ui`
- `--pkg-prefix <mod/path>`: Det fullstendige modulprefikset for API-gruppepakken (obligatorisk, f.eks. `anydb/api/demo/app/api`)
- `--write-pkg`: Tvinger overskriving av `<gen>/moon.pkg` (standard er å opprette filen kun hvis den ikke finnes)
- `-h` / `--help`: Viser kommandolinjebruksinformasjon

## Skanningskonvensjoner og utganger

### Gjenkjente parameterroller

Generatoren injiserer automatisk kjøretidskontekst eller avkoder nettverksparametere basert på parametertypene i `pub async fn`:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: Injiserer forespørselskontekst samt håndtak for skriving av responshoder/Cookies (markerer automatisk `writes_head: true` når `SetCookie` eller `SetHeader` er erklært)
- `@core.StreamTx[T]`: Markerer funksjonen som et strømmende endepunkt (`is_stream: true`) og pakker inn en strømmende avsender
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: Injiserer ved behov asynkrone ekstraktorer og genererer tilsvarende autentiserings- eller captcha-tilknytninger for frontend
- Øvrige vanlige parametere: Behandles som nettverksinndata, og det genereres tilhørende `icode`-avkoder

### Beskrivelse av genererte filer

- `<api>/<group>/*.icode.mbt`: Genererer koder/avkoder for typer merket med `#icode._` i API-kildekoden
- `<gen>/func.mbt`: Lagrer konstantkartleggingen `FUNC_<GROUP>_<FUNC>` og historiske plassholderkommentarer i formen `// removed: ...`
- `<gen>/<group>.mbt` og `<gen>/<group>.icode.mbt`: Implementasjoner av `RpcHandler`, tjenestekonstruktører og flerparameteravkoder for hver gruppe
- `<gen>/mount.mbt` og `<gen>/moon.pkg`: En `mount`-funksjon som monterer alle `PUT /<group>`-rutene i ett og en liste over pakkeavhengigheter
- `<js>/<Group>.hix/api.js` og `api.d.ts`: Frontend-grensesnitt for `icode`-koding/avkoding og anrop, levert per gruppe
