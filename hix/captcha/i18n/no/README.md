# hix/captcha

Punktbasert captcha-midlet og wire-protokoll-innpakning for `hix` RPC-tjener.

Etter at HTTP-routemidlet er montert, håndteres utlevering av oppgaver ved `POST /captcha` automatisk. Når RPC-behandlingsfunksjonen kaller `extract_captcha`, dekodes brukerklikkkoordinater fra den utvidede lasten i batchforespørselen, den underliggende verifikasjonen kjøres, og ved feil eller manglende data leveres automatisk en ny oppgave og en `Captcha`-statusramme.

Den underliggende partikkelbaserte captcha-motoren finnes i [captcha](https://github.com/anydb-run/api/tree/main/captcha). Tilstandsfrøt frølagring basert på Valkey/Redis finnes i [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Brukseksempel

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Monter captcha-midlet og hent ut verifisering i den beskyttede RPC-endepunktet:

```moonbit
// Initialiser den underliggende captcha-instansen og monter midlet (lytter som standard til POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Kall uttakeren inne i RPC-grensesnittet som krever menneske-maskin-verifisering
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Grensesnittbeskrivelse

### Midlet og uttaker

- `DEFAULT_CAPTCHA_PATH`: Standardrute for utfordringsgenerering, `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: Maksimalt tillatt antall byte for den utvidede lasten for klikksvar
- `CaptchaLayer(cap, path?)`: Implementerer `@srv.Layer`, fanger opp `POST <path>`, returnerer en `icode`-kodet utfordring og setter `Cache-Control: no-store`, samt injiserer verifikasjonsbakenden for nedstrøms RPC
- `Captcha()`: Markørtype for vellykket captcha
- `extract_captcha(ctx)`: Dekoder klikksvaret fra `ctx.captcha_answer()` og verifiserer (verifiseres bare én gang per batch); ved mangel eller verifikasjonsfeil genereres en ny utfordring og en `Status(Captcha, ...)` med kodet last kastes

### Wire-protokoll og kodingshjelp

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: Innpakningstype for fast 16 byte lang captcha-frø
- `WireKind` / `WireRound` / `WireChallenge`: Wire-protokollstrukturer for utfordringer, samsvarer med frontendens `Captcha.hix`, støtter `icode_encode()` og `icode_decode(bytes, limit?)`
- `ClickAnswer`: Svarsstruktur som sendes fra frontend, inneholder `seed` og `clicks`-koordinattabell
- `encode_challenge(ch)`: Konverterer `@captcha.Challenge` til `WireChallenge` og koder til byte
- `decode_click_answer(bytes)`: Dekoder klientsvaret og returnerer `(seed, Array[@captcha.Click])`
