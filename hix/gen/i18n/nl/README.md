# hix/gen

De `hix`-RPC-codegenerator genereert automatisch MoonBit-routerings- en distributiecode en frontend JS/TS-oproepstubs vanuit de broncode van de server-API.

scant de MoonBit `pub async fn`-interfaces en `#icode._`-datatypen in de opgegeven map, wijst automatisch stabiele numerieke functie-ID's toe en slaat deze persistent op (met behoud van placeholders voor verwijderde functies), en genereert tegelijkertijd een `icode`-encoder/decoder, een server-side `RpcHandler`-adapter en frontend-typeverklaringen.

Zie [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) voor de server-runtime en [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) voor de protocoldefinitie.

## Gebruik

Deze tool wordt alleen gebouwd en uitgevoerd voor het Native-doel. Geef de scanmap en het uitvoerpad op via opdrachtregelparameters:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Uitleg van veelgebruikte opdrachtregelparameters:

- `--api <dir>`: de rootmap van de te scannen API-groepen, standaard `api`
- `--gen <dir>`: de uitvoermap voor de gegenereerde MoonBit-distributiecode, standaard `gen`
- `--js <dir>`: de map voor de gegenereerde JS- en `.d.ts`-clientcode, standaard `web/ui`
- `--pkg-prefix <mod/path>`: het volledige moduleprefix van de API-groep (verplicht, bijvoorbeeld `anydb/api/demo/app/api`)
- `--write-pkg`: forceer het overschrijven van `<gen>/moon.pkg` (standaard wordt dit bestand alleen aangemaakt als het niet bestaat)
- `-h` / `--help`: toont de hulpinformatie voor de opdrachtregel

## Scanningconventies en outputbestanden

### Herkenbare parameterrollen

De generator injecteert automatisch runtimecontext of decodeert onlineparameters op basis van het parametertype van `pub async fn`:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: injecteert de requestcontext en schrijfhandles voor responseheaders/Cookies (het declareren van `SetCookie` of `SetHeader` markeert automatisch `writes_head: true`)
- `@core.StreamTx[T]`: markeert de functie als streaming-endpoint (`is_stream: true`) en omhult de streaming-zender
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: injecteert op aanvraag asynchrone extractoren en genereert overeenkomstige frontend-bindingen voor authenticatie of verificatiecodes
- Overige reguliere parameters: worden behandeld als online invoerparameters en genereren de bijbehorende `icode`-decoder

### Uitleg van gegenereerde bestanden

- `<api>/<group>/*.icode.mbt`: genereert encoders/decoders voor typen die in de API-broncode zijn gemarkeerd met `#icode._`
- `<gen>/func.mbt`: slaat persistent de `FUNC_<GROUP>_<FUNC>`-constante-mapping en historische `// removed: ...`-placeholdercommentaren op
- `<gen>/<group>.mbt` en `<gen>/<group>.icode.mbt`: de `RpcHandler`-implementatie, serviceconstructor en multi-parameterdecoder voor elke groep
- `<gen>/mount.mbt` en `<gen>/moon.pkg`: de `mount`-functie die alle `PUT /<group>`-routes in één keer koppelt, en een lijst met pakketafhankelijkheden
- `<js>/<Group>.hix/api.js` en `api.d.ts`: frontend-interfaces voor `icode`-encodering/decoding en oproepen, per groep gegenereerd
