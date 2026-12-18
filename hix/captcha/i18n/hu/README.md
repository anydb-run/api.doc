# hix/captcha

A `hix` RPC-kiszolgálóhoz készült kattintásos CAPTCHA-köztesprogram és vonalprotokoll-csomagolás.

Az HTTP-útvonal-köztesprogram csatolása után automatikusan kezeli a `POST /captcha` feladatkiküldést, és amikor az RPC-feldolgozó függvény meghívja az `extract_captcha` függvényt, a kötegelt kérés bővítményterheléséből dekódolja a felhasználó kattintási koordinátáit, meghívja az alsóbb szintű ellenőrzést, illetve hiba vagy hiány esetén automatikusan új feladatot és `Captcha` állapotkeretet küld.

Az alsóbb szintű részecskés CAPTCHA-motor részleteiért lásd: [captcha](https://github.com/anydb-run/api/tree/main/captcha); a Valkey/Redis alapú állapotmentes magtárolásért lásd: [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Használati példa

Importálás a `moon.pkg` fájlban:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

A CAPTCHA-köztesprogram csatolása és az ellenőrzés lekérése a védett RPC-végponton:

```moonbit
// Az alsóbb szintű CAPTCHA-példány inicializálása és a köztesprogram csatolása (alapértelmezés szerint a POST /captcha útvonalat figyeli)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Az ellenőrzés lekérése a felhasználó-robot-ellenőrzést igénylő RPC-interfészen belül
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Felületi leírás

### Köztesprogram és lekérő függvény

- `DEFAULT_CAPTCHA_PATH`: a kihívások generálásának alapértelmezett útvonala: `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: a kattintási válasz bővítményterhelésének maximális megengedett bájtszáma
- `CaptchaLayer(cap, path?)`: megvalósítja az `@srv.Layer` interfészt; a `POST <path>` kéréseket elfogva `icode`-kódolt kihívást ad vissza, és `Cache-Control: no-store` fejlécet állít be, miközben az alatta futó RPC-k számára beinjektálja az ellenőrzési háttérrendszert
- `Captcha()`: a CAPTCHA-ellenőrzés megjelölésére szolgáló típus
- `extract_captcha(ctx)`: dekódolja a kattintási választ a `ctx.captcha_answer()` értékből, majd ellenőrzi azt (ugyanazon kötegben csak egyszer); hiány vagy ellenőrzési hiba esetén új kihívást generál, és kódolt terhelésű `Status(Captcha, ...)` kivételt dob

### Vonalprotokoll- és kódolási segédeszközök

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: rögzített hosszúságú, 16 bájtos CAPTCHA-magot csomagoló típus
- `WireKind` / `WireRound` / `WireChallenge`: a front-end `Captcha.hix` moduljával összhangban álló kihívás-vonalprotokoll-struktúrák, amelyek támogatják az `icode_encode()` és az `icode_decode(bytes, limit?)` függvényeket
- `ClickAnswer`: a front-end által beküldött válaszstruktúra, amely tartalmazza a `seed` értéket és a `clicks` koordinátatömböt
- `encode_challenge(ch)`: az `@captcha.Challenge` objektumot `WireChallenge` típusra alakítja, majd bájtokká kódolja
- `decode_click_answer(bytes)`: dekódolja a kliens válaszát, és `(seed, Array[@captcha.Click])` értéket ad vissza
