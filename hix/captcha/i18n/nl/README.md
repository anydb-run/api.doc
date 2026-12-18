# hix/captcha

Middleware voor deel-uit-captcha's en een verpakkingslaag voor het wireprotocol, gericht op de `hix`-RPC-server.

Na het koppelen van de HTTP-routemiddleware wordt het versturen van captcha-vragen via `POST /captcha` automatisch afgehandeld. Wanneer de RPC-verwerkingsfunctie `extract_captcha` aanroept, worden de door de gebruiker aangeklikte coördinaten gedecodeerd uit de uitbreidingspayload van de batchaanvraag, wordt de onderliggende verificatie aangeroepen, en worden bij een mislukking of ontbrekende gegevens automatisch een nieuw vraagstuk en een `Captcha`-statusframe verzonden.

Zie [captcha](https://github.com/anydb-run/api/tree/main/captcha) voor de onderliggende deeltjes-captcha-engine. Zie [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) voor de stateless seedopslag op basis van Valkey/Redis.

## Gebruiksvoorbeeld

Importeer in `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Koppel de captcha-middleware en extraheer/verifieer op beschermde RPC-endpoints:

```moonbit
// Initialiseer de onderliggende captcha-instantie en koppel de middleware (luistert standaard naar POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Roep de extractor aan binnen RPC-interfaces die mens-machineverificatie vereisen
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Interfacebeschrijving

### Middleware en extractor

- `DEFAULT_CAPTCHA_PATH`: het standaardpad voor het genereren van uitdagingen, `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: het maximaal toegestane aantal bytes voor de uitbreidingspayload met klikantwoorden
- `CaptchaLayer(cap, path?)`: implementeert `@srv.Layer`, onderschept `POST <path>`, retourneert een met `icode` gecodeerde uitdaging en stelt `Cache-Control: no-store` in; tegelijkertijd wordt de verificatie-backend geïnjecteerd voor de omlaagse RPC-laag
- `Captcha()`: markertype voor geslaagde captcha-verificatie
- `extract_captcha(ctx)`: decodeert en verifieert het klikantwoord uit `ctx.captcha_answer()` (slechts één keer per batch geverifieerd); bij ontbrekende of mislukte verificatie wordt een nieuwe uitdaging gegenereerd en wordt `Status(Captcha, ...)` met een gecodeerde payload gegenereerd

### Wireprotocol en coderingshulpmiddelen

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: wrappertype voor een captcha-seed met een vaste lengte van 16 bytes
- `WireKind` / `WireRound` / `WireChallenge`: wireprotocolstructuren voor uitdagingen, afgestemd op de frontend `Captcha.hix`; ondersteunen `icode_encode()` en `icode_decode(bytes, limit?)`
- `ClickAnswer`: antwoordstructuur die door de frontend wordt ingediend, inclusief `seed` en een coördinatenarray van `clicks`
- `encode_challenge(ch)`: converteert `@captcha.Challenge` naar `WireChallenge` en codeert dit naar bytes
- `decode_click_answer(bytes)`: decodeert het clientantwoord en retourneert `(seed, Array[@captcha.Click])`
