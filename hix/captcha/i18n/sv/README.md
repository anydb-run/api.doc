# hix/captcha

Middleware för klickbaserade valideringskoder och linjeprotokollinkapsling för `hix`-RPC-servern.

Efter att HTTP-routningsmiddlewaren har monterats hanteras automatiskt utskick av valideringsfrågor via `POST /captcha`. När RPC-hanteringsfunktionen anropar `extract_captcha` avkodas användarens klickkoordinater från den utökade nyttolasten i batchförfrågningar, en underliggande validering anropas, och vid misslyckande eller saknad skickas automatiskt en ny fråga samt en `Captcha`-statusram.

Den underliggande partikelbaserade valideringsmotorn beskrivs i [captcha](https://github.com/anydb-run/api/tree/main/captcha). Den tillståndslösa lagringen av startvärden med Valkey/Redis beskrivs i [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Användningsexempel

Importera i `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Montera valideringsmiddlewaren och extrahera validering i den skyddade RPC-slutpunkten:

```moonbit
// Initiera den underliggande valideringsinstansen och montera middlewaren (lyssnar som standard på POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Anropa extraktorn inuti det RPC-gränssnitt som kräver människa-maskin-validering
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Gränssnittsbeskrivning

### Middleware och extraktor

- `DEFAULT_CAPTCHA_PATH`: Standardväg för generering av utmaningar, `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: Maximalt tillåtet antal byte för den utökade nyttolasten med klicksvar
- `CaptchaLayer(cap, path?)`: Implementerar `@srv.Layer`, fångar upp `POST <path>`, returnerar en `icode`-kodad utmaning och sätter `Cache-Control: no-store`. Samtidigt injiceras en valideringsbackend för efterföljande RPC-anrop.
- `Captcha()`: Markörtyp för godkänd valideringskod
- `extract_captcha(ctx)`: Avkodar klicksvaret från `ctx.captcha_answer()` och validerar det (valideras endast en gång per batch); om svaret saknas eller valideringen misslyckas genereras en ny utmaning och en `Status(Captcha, ...)` med den kodade nyttolasten kastas.

### Hjälpmedel för linjeprotokoll och kodning

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: Omslagsklass för ett 16-byte valideringsstartvärde med fast längd
- `WireKind` / `WireRound` / `WireChallenge`: Struktur för utmaningars linjeprotokoll som är anpassad till frontendens `Captcha.hix`, med stöd för `icode_encode()` och `icode_decode(bytes, limit?)`
- `ClickAnswer`: Struktur för svar från frontend, innehållande `seed` och en array med `clicks`-koordinater
- `encode_challenge(ch)`: Konverterar `@captcha.Challenge` till `WireChallenge` och kodar den till byte
- `decode_click_answer(bytes)`: Avkodar klientens svar och returnerar `(seed, Array[@captcha.Click])`
