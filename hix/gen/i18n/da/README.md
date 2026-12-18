# hix/gen

`hix` RPC-kodegenerator, der automatisk genererer MoonBit-rutefordelingskode og frontend JS/TS-kaldstubber ud fra serverens API-kildekode.

Gennemgår MoonBit-`pub async fn`-grænseflader og `#icode._`-datatyper i den angivne mappe, tildeler og gemmer stabile numeriske funktions-ID'er (bevarer pladsholdere for slettede funktioner) og producerer desuden `icode`-kodere/afkodere, server-side `RpcHandler`-adaptere og frontend-typeerklæringer.

Serverens runtime: se [hix/core](https://github.com/anydb-run/api/tree/main/hix/core); protokoldefinitioner: se [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Køreinstruktioner

Værktøjet bygges og køres kun til Native-målet. Scanmappen og outputstien angives via kommandolinjeindstillinger:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Oversigt over almindelige kommandolinjeindstillinger:

- `--api <dir>`: Rodmappen for den API-gruppe, der skal gennemgås. Standard: `api`
- `--gen <dir>`: Outputmappe for den genererede MoonBit-rutefordelingskode. Standard: `gen`
- `--js <dir>`: Mappe til den genererede JS- og `.d.ts`-klientkode. Standard: `web/ui`
- `--pkg-prefix <mod/path>`: Det fulde modulpræfix for API-gruppens pakke (påkrævet, f.eks. `anydb/api/demo/app/api`)
- `--write-pkg`: Tvinger overskrivning af `<gen>/moon.pkg` (standard: oprettes kun, hvis filen ikke findes)
- `-h` / `--help`: Viser kommandolinjebrugsanvisning

## Gennemgangsregler og producerede filer

### Identificerede parameterroller

Generatoren indsprøjter automatisk runtime-kontekst eller afkoder anropsparametre baseret på parametertyperne i `pub async fn`:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: Indsprøjter anropskontekst samt håndtag til at skrive responseheaders/Cookies (angivelse af `SetCookie` eller `SetHeader` markerer automatisk `writes_head: true`)
- `@core.StreamTx[T]`: Markerer funktionen som streaming-endpoint (`is_stream: true`) og indhyller en streaming-sender
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: Indsprøjter efter behov asynkrone ekstraktorer og genererer tilsvarende frontend-bindinger til godkendelse eller captcha
- Øvrige almindelige parametre: Behandles som indgående anropsparametre, og der genereres tilsvarende `icode`-afkodere

### Beskrivelse af genererede filer

- `<api>/<group>/*.icode.mbt`: Producerer kodere/afkodere for de typer i API-kildekoden, der er markeret med `#icode._`
- `<gen>/func.mbt`: Gemmer konstantkortlægningen `FUNC_<GROUP>_<FUNC>` samt historiske pladsholderkommentarer i formen `// removed: ...`
- `<gen>/<group>.mbt` og `<gen>/<group>.icode.mbt`: Implementeringer af `RpcHandler`, servicekonstruktorer og afkodere til flere parametre for hver gruppe
- `<gen>/mount.mbt` og `<gen>/moon.pkg`: En `mount`-funktion, der med ét kommando monterer alle `PUT /<group>`-ruter, samt en liste over pakkeafhængigheder
- `<js>/<Group>.hix/api.js` og `api.d.ts`: Frontend-grænseflader til `icode`-kodning/afkodning og anrop, opdelt efter gruppe
