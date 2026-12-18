# hix/captcha

Klaka kontrolkoda mezaĵo kaj liniprotokola enkapsulado por la `hix` RPC-servilo.

Post montado de la HTTP-ruta mezaĵo, aŭtomate traktas la sendadon de demandoj ĉe `POST /captcha`; kiam la RPC-traktada funkcio vokas `extract_captcha`, dekodas la uzantajn klikajn koordinatojn el la ŝarĝo de amaspetoj, vokas la suban kontrolon kaj, ĉe malsukceso aŭ manko, aŭtomate sendas novan demandon kaj `Captcha`-statframe.

La suba partikla kontrolkoda inĝeno troviĝas ĉe [captcha](https://github.com/anydb-run/api/tree/main/captcha); la senstata semstorejo bazita sur Valkey/Redis troviĝas ĉe [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Ekzemplo de uzo

Enkonduku en `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Montu la kontrolkoda mezaĵo kaj ekstraktu la kontrolon ĉe protektitaj RPC-finaĵoj:

```moonbit
// Inicializu la suban kontrolkoda instancon kaj montu la mezaĵon (defaŭlte aŭskultante POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// En RPC-interfacoj bezonantaj hom-maŝinan kontrolon, voku la eltirilon
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Interfaca priskribo

### Mezaĵoj kaj eltiriloj

- `DEFAULT_CAPTCHA_PATH`: la defaŭlta vojo por generi defion `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: la maksimuma permesata bajtnombro por la ŝarĝo de klikrespondoj
- `CaptchaLayer(cap, path?)`: efektivigas `@srv.Layer`, interkaptas `POST <path>`, redonas defion koditan per `icode` kaj metas `Cache-Control: no-store`; samtempe ĝi enigas la kontrolan backendon por la subaj RPC-oj
- `Captcha()`: tipo por marko de kontrolkoda paso
- `extract_captcha(ctx)`: dekodas la klikrespondojn el `ctx.captcha_answer()` kaj kontrolas ilin (nur unufoje por la sama amaso); se ili mankas aŭ la kontrolo malsukcesas, ĝi generas novan defion kaj ĵetas `Status(Captcha, ...)` kun kodita ŝarĝo

### Helpiloj por liniprotokolo kaj kodado

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: pakita tipo por 16-bajta semo de kontrolkodo
- `WireKind` / `WireRound` / `WireChallenge`: strukturoj de la liniprotokola defio kongruaj kun la fronta `Captcha.hix`, subtenantaj `icode_encode()` kaj `icode_decode(bytes, limit?)`
- `ClickAnswer`: strukturo de respondo sendita de la fronto, inkluzivanta `seed` kaj aron de klikaj koordinatoj `clicks`
- `encode_challenge(ch)`: konvertas `@captcha.Challenge` al `WireChallenge` kaj kodas ĝin al bajtoj
- `decode_click_answer(bytes)`: dekodas la respondon de la kliento kaj redonas `(seed, Array[@captcha.Click])`
