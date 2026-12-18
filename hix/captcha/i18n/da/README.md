# hix/captcha

Middleware til klik-baseret captcha samt wireprotokol-indslibning til `hix`-RPC-serveren.

Efter montering af HTTP-rutningsmiddleware håndteres udsendelse af opgaver via `POST /captcha` automatisk. Når RPC-behandlingsfunktionen kalder `extract_captcha`, afkodes brugerens klikkoordinater fra det udvidede payload i batchforespørgslen, den underliggende validering udføres, og ved fejl eller manglende data udsendes automatisk en ny opgave samt en `Captcha`-statusramme.

Den underliggende partikelbaserede captcha-motor findes i [captcha](https://github.com/anydb-run/api/tree/main/captcha). Den tilstandsløse seed-lagring baseret på Valkey/Redis findes i [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Brugseksempel

Importér i `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Monter captcha-middleware og udtræk valideringsoplysninger på beskyttede RPC-endepunkter:

```moonbit
// Initialiser den underliggende captcha-instans, og monter middleware (lytter som standard på POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Kald udtrækkeren inde i RPC-grænseflader, der kræver menneske-maskine-validering
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Grænsefladebeskrivelse

### Middleware og udtrækker

- `DEFAULT_CAPTCHA_PATH`: Standardsti til udfordringssgenerering: `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: Maksimalt tilladte antallet bytes i det udvidede payload for klikbesvarelser
- `CaptchaLayer(cap, path?)`: Implementerer `@srv.Layer`. Afbryder `POST <path>`, returnerer en `icode`-kodet udfordring og sætter `Cache-Control: no-store`. Samtidig injiceres en valideringsbackend for efterfølgende RPC.
- `Captcha()`: Markørtype for bestået captcha
- `extract_captcha(ctx)`: Afkoder klikbesvarelsen fra `ctx.captcha_answer()` og validerer den (kun én validering pr. batch); ved manglende eller ugyldig besvarelse genereres en ny udfordring, og der kastes en `Status(Captcha, ...)` med et kodet payload.

### Wireprotokol og kodningshjælpemidler

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: Indpakningstype for fast 16-byte captcha-seed
- `WireKind` / `WireRound` / `WireChallenge`: Udfordringswireprotokol-strukturer i overensstemmelse med `Captcha.hix` på frontend. Understøtter `icode_encode()` samt `icode_decode(bytes, limit?)`
- `ClickAnswer`: Struktur for den besvarelse, frontend indsender, med `seed` og en `clicks`-koordinatarray
- `encode_challenge(ch)`: Konverterer `@captcha.Challenge` til `WireChallenge` og koder den som bytes
- `decode_click_answer(bytes)`: Afkoder klientens besvarelse og returnerer `(seed, Array[@captcha.Click])`
