# hix/captcha

Klikbevestigingsmiddellaaier en lynprotokolinkapsuling vir die `hix`-RPC-bediener.

Nadat die HTTP-roetingsmiddellaaier gekoppel is, word `POST /captcha`-vrae outomaties afgestuur; wanneer die RPC-verwerkingsfunksie `extract_captcha` aanroep, word die gebruiker se klikkoördinate uit die uitgebreide belading van die batch-aanvraag ontslei, die onderliggende verifikasie aangeroep, en by mislukking of ontbrekende data word outomaties 'n nuwe vraag en 'n `Captcha`-statusraam afgestuur.

Die onderliggende deeltjiebevestigingsenjin word beskryf by [captcha](https://github.com/anydb-run/api/tree/main/captcha); die toestandlose saadberging gebaseer op Valkey/Redis is te vind by [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Gebruiksvoorbeeld

Voer dit in `moon.pkg` in:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Koppel die bevestigingsmiddellaaier en onttrek en verifieer dit by die beskermde RPC-eindpunt:

```moonbit
// Initialiseer die onderliggende bevestigingsinstansie en koppel die middellaaier (luister standaard na POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Roep die onttrekkingsfunksie binne RPC-interfaces waar mens-masjien-verifikasie vereis word
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Interfacebeskrywing

### Middellaaier en onttrekkingsfunksie

- `DEFAULT_CAPTCHA_PATH`: Die standaardroete vir uitdagingsgenerering `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: Die maksimum toegestane aantal grepe vir die uitgebreide klikantwoordbelading
- `CaptchaLayer(cap, path?)`: Implementeer `@srv.Layer`, onderskep `POST <path>`, gee `icode`-gekodeerde uitdagings terug en stel `Cache-Control: no-store`; voeg terselfdertyd die verifikasie-agterkant vir die onderstroomse RPC by
- `Captcha()`: Die merktipe vir bevestigingsgoedkeuring
- `extract_captcha(ctx)`: Ontsleutel die klikantwoord uit `ctx.captcha_answer()` en verifieer dit (slegs een keer per batch); indien ontbrekende of verifikasie misluk, genereer 'n nuwe uitdaging en gooi `Status(Captcha, ...)` met die gekodeerde belading uit

### Lynprotokol en koderinghulpmiddels

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: 'n Omhulsel-tipe vir 'n vaste 16-greep-bevestigingssaad
- `WireKind` / `WireRound` / `WireChallenge`: Strukture vir die uitdaging-lynprotokol wat ooreenstem met die voorkant se `Captcha.hix`, met ondersteuning vir `icode_encode()` en `icode_decode(bytes, limit?)`
- `ClickAnswer`: Die antwoordstruktuur wat deur die voorkant ingedien word, met `seed` en 'n `clicks`-koördinaatarray
- `encode_challenge(ch)`: Skakel `@captcha.Challenge` om na `WireChallenge` en kodeer dit as grepe
- `decode_click_answer(bytes)`: Ontsleutel die kliënt se antwoord en gee `(seed, Array[@captcha.Click])` terug
