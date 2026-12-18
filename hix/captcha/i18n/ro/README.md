# hix/captcha

Middleware pentru captchă prin selecție de puncte și încapsulare a protocolului de linie pentru serverul RPC `hix`.

După montarea middleware-ului de rutare HTTP, se gestionează automat trimiterea întrebărilor la `POST /captcha`, iar când funcția de procesare RPC apelează `extract_captcha`, se decodifică din payload-ul extins al cererilor în lot coordonatele clicurilor utilizatorului, se apelează verificarea de nivel inferior și, în caz de eșec sau lipsă, se trimit automat o nouă întrebare și un cadru de stare `Captcha`.

Motorul de captchă cu particule de nivel inferior se găsește în [captcha](https://github.com/anydb-run/api/tree/main/captcha), iar stocarea fără stare a semințelor bazată pe Valkey/Redis se găsește în [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Exemplu de utilizare

Importați în `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Montați middleware-ul de captchă și extrageți verificarea la endpointul RPC protejat:

```moonbit
// Inițializați instanța de captchă de nivel inferior și montați middleware-ul (implicit ascultă la POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Apelați extractorul în interiorul interfeței RPC care necesită verificare om-mașină
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Descrierea interfețelor

### Middleware și extractor

- `DEFAULT_CAPTCHA_PATH`: calea implicită a rutei de generare a provocării `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: numărul maxim permis de octeți pentru payload-ul extins al răspunsului prin clic
- `CaptchaLayer(cap, path?)`: implementează `@srv.Layer`, interceptează `POST <path>`, returnează provocarea codificată `icode` și setează `Cache-Control: no-store`, injectând totodată backend-ul de verificare pentru RPC-urile din aval
- `Captcha()`: tipul de marcator pentru captchă validă
- `extract_captcha(ctx)`: decodifică răspunsul prin clic din `ctx.captcha_answer()` și îl verifică (o singură verificare pe lot); în caz de lipsă sau eșec al verificării, generează o nouă provocare și aruncă `Status(Captcha, ...)` cu payload codificat

### Asistență pentru protocolul de linie și codificare

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: tip de încapsulare pentru semințe de captchă de lungime fixă, de 16 octeți
- `WireKind` / `WireRound` / `WireChallenge`: structuri de protocol de linie pentru provocări, aliniate cu `Captcha.hix` din frontend, care suportă `icode_encode()` și `icode_decode(bytes, limit?)`
- `ClickAnswer`: structura de răspuns trimisă de frontend, care conține `seed` și un tablou de coordonate `clicks`
- `encode_challenge(ch)`: convertește `@captcha.Challenge` în `WireChallenge` și îl codifică în octeți
- `decode_click_answer(bytes)`: decodifică răspunsul clientului și returnează `(seed, Array[@captcha.Click])`
