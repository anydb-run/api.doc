# hix/gen

`hix` RPC-kodgenerator som automatiskt genererar MoonBit-routningskod och JS/TS-stubbar för frontend-anrop från serverns API-källkod.

Skannar MoonBit-gränssnitt med `pub async fn` samt datatyper med `#icode._` i den angivna katalogen, tilldelar och sparar stabila numeriska funktions-ID (med platshållare för raderade funktioner) och genererar samtidigt `icode`-kodare/avkodare, serverns `RpcHandler`-adapter samt typdeklarationer för frontenden.

Se [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) för serverns runtime och [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) för protokolldefinitionen.

## Körning

Verktyget byggs och körs endast för Native-mål. Ange skanningskatalog och utdatasökvägar via kommandoradsargument:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Beskrivning av vanliga kommandoradsargument:

- `--api <dir>`: Rotkatalog för API-grupper som ska skannas, standard är `api`
- `--gen <dir>`: Utdatakatalog för den genererade MoonBit-routningskoden, standard är `gen`
- `--js <dir>`: Katalog för den genererade JS- och `.d.ts`-klientkoden, standard är `web/ui`
- `--pkg-prefix <mod/path>`: Fullständigt modulprefix för API-gruppens paket (obligatoriskt, t.ex. `anydb/api/demo/app/api`)
- `--write-pkg`: Tvingar fram skrivning av `<gen>/moon.pkg` (standard: skapas endast om filen inte finns)
- `-h` / `--help`: Visar information om kommandoradsanvändning

## Skanningskonventioner och utdata

### Identifiering av parameterroller

Generatorn injicerar automatiskt runtime-kontext eller avkodar inkommande parametrar baserat på parametertyperna i `pub async fn`:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: Injicerar begärandekontext samt hanterare för att skriva svarshuvuden/Cookies (deklaration av `SetCookie` eller `SetHeader` markerar automatiskt `writes_head: true`)
- `@core.StreamTx[T]`: Markerar funktionen som strömande endpoint (`is_stream: true`) och omsluter strömsändaren
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: Injicerar vid behov asynkrona extraherare och genererar motsvarande bindningar för autentisering eller verifieringskoder i frontenden
- Övriga vanliga parametrar: Hanteras som inkommande parametrar och genererar motsvarande `icode`-avkodare

### Beskrivning av genererade filer

- `<api>/<group>/*.icode.mbt`: Genererar kodare/avkodare för typer i API-källkoden som markerats med `#icode._`
- `<gen>/func.mbt`: Sparar mappningen av konstanter i formatet `FUNC_<GROUP>_<FUNC>` samt historiska platshållarkommentarer i formatet `// removed: ...`
- `<gen>/<group>.mbt` och `<gen>/<group>.icode.mbt`: Implementeringar av `RpcHandler`, servicekonstruktorer och flerparametrade avkodare per grupp
- `<gen>/mount.mbt` och `<gen>/moon.pkg`: En `mount`-funktion som med ett kommando monterar alla `PUT /<group>`-rutter samt en lista över paketberoenden
- `<js>/<Group>.hix/api.js` och `api.d.ts`: Frontend-gränssnitt för `icode`-kodning, -avkodning och anrop, utdata per grupp
