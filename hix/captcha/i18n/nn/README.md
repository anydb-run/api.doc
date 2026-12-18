# hix/captcha

Mellomvare for klikkbaserte valideringskode og enkling av linjeprotokoll for `hix`-RPC-tenaren.

Etter at HTTP-rutemellomvaren er montert, handterer han automatisk utlevering av oppgåver ved `POST /captcha`. Når RPC-handteringsfunksjonen kallar `extract_captcha`, dekodar han brukarane sine klikkkoordinatar frå utvidingslasta i batchforespurnaden, kallar den underliggjande valideringa og utleverer automatisk ei ny oppgåve og ein `Captcha`-statusramme dersom valideringa slår feil eller svaret manglar.

Den underliggjande partikkelbaserte valideringsmotoren finn ein i [captcha](https://github.com/anydb-run/api/tree/main/captcha), og den tilstandsfrå seed-lagringa basert på Valkey/Redis i [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Brukardøme

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Monter valideringskode-mellomvaren og hent og valider ved verna RPC-endepunkt:

```moonbit
// Initialiser den underliggjande valideringskode-instansen og monter mellomvaren (lyttar standard på POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Kall uttaren inne i RPC-grensesnittet som krev menneske-maskin-validering
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Grensesnittskildring

### Mellomvare og uttar

- `DEFAULT_CAPTCHA_PATH`: standardrute for generering av utfordringar, `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: maksimalt tillaten tal på byte i utvidingslasta for klikksvar
- `CaptchaLayer(cap, path?)`: implementerer `@srv.Layer`, fangar opp `POST <path>`, returnerer ei utfordring kodet med `icode` og set `Cache-Control: no-store`, samstundes som han injiserer valideringsbackenden i nedstraums RPC
- `Captcha()`: markeringstype for godkjend valideringskode
- `extract_captcha(ctx)`: dekodar klikksvaret frå `ctx.captcha_answer()` og validerer det (berre éin gong per batch); dersom svaret manglar eller valideringa slår feil, genererer han ei ny utfordring og kastar ein `Status(Captcha, ...)` med kodet last

### Hjelpemiddel for linjeprotokoll og kodering

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: innpakningstype for valideringskode-seed med fast lengd på 16 byte
- `WireKind` / `WireRound` / `WireChallenge`: strukturar for utfordringslinjeprotokollen som samsvarar med `Captcha.hix` på frontend, med støtte for `icode_encode()` og `icode_decode(bytes, limit?)`
- `ClickAnswer`: svarstruktur frå frontend, med `seed` og ei koordinatliste `clicks`
- `encode_challenge(ch)`: konverterer `@captcha.Challenge` til `WireChallenge` og kodar han som byte
- `decode_click_answer(bytes)`: dekodar svaret frå klienten og returnerer `(seed, Array[@captcha.Click])`
