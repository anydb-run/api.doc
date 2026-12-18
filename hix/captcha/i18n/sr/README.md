# hix/captcha

Middleware za CAPTCHA potvrde klikom i enkapsulacija linijskog protokola za `hix` RPC server.

Nakon montiranja HTTP middleware-a, automatski obrađuje izdavanje pitanja na `POST /captcha`, a kada RPC funkcija za obradu pozove `extract_captcha`, dekodira koordinate klikova korisnika iz proširenog opterećenja grupnog zahteva, poziva donju verifikaciju i u slučaju neuspeha ili nedostajanja podataka automatski izdaje novo pitanje i `Captcha` okvir stanja.

Donji sloj enginesa za CAPTCHA potvrde nalazi se u [captcha](https://github.com/anydb-run/api/tree/main/captcha), a bezdržno skladištenje semenki zasnovano na Valkey/Redis-u u [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Primer upotrebe

Uvesti u `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Montirati CAPTCHA middleware i izvršiti izdvajanje provere na zaštićenoj RPC tački:

```moonbit
// Inicijalizovati donji sloj instanci CAPTCHA potvrde i montirati middleware (podrazumevano prati POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Unutar RPC interfejsa koji zahteva proveru čovek-mašina pozvati ekstraktor
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Opis interfejsa

### Middleware i ekstraktor

- `DEFAULT_CAPTCHA_PATH`: podrazumevana putanja rute za generisanje izazova `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: maksimalno dozvoljeni broj bajtova proširenog opterećenja odgovora klikom
- `CaptchaLayer(cap, path?)`: implementira `@srv.Layer`, presreće `POST <path>`, vraća izazov kodiran u `icode` i postavlja `Cache-Control: no-store`, a istovremeno ubacuje pozadinski sistem za verifikaciju u donji RPC sloj
- `Captcha()`: tip oznake za uspešno prolaženje CAPTCHA potvrde
- `extract_captcha(ctx)`: dekodira odgovor klikom iz `ctx.captcha_answer()` i izvršava proveru (u istoj seriji proverava se samo jednom); u slučaju nedostajanja ili neuspeha provere generiše novi izazov i baciti `Status(Captcha, ...)` sa kodiranim opterećenjem

### Linijski protokol i pomoćno kodiranje

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: tip omotača za semenku CAPTCHA potvrde fiksne dužine od 16 bajtova
- `WireKind` / `WireRound` / `WireChallenge`: strukture linijskog protokola izazova usklađene sa frontend `Captcha.hix`, podržavaju `icode_encode()` i `icode_decode(bytes, limit?)`
- `ClickAnswer`: struktura odgovora koju šalje frontend, sadrži `seed` i niz koordinata `clicks`
- `encode_challenge(ch)`: konvertuje `@captcha.Challenge` u `WireChallenge` i kodira ga u bajtove
- `decode_click_answer(bytes)`: dekodira odgovor klijenta i vraća `(seed, Array[@captcha.Click])`
