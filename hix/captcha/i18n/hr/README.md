# hix/captcha

Middleware za CAPTCHA odabira točkom i omotač linijskog protokola za `hix` RPC poslužitelj.

Nakon montiranja HTTP middlewarea za rute automatski obrađuje slanje zadataka na `POST /captcha`, a kada RPC funkcija obrade pozove `extract_captcha`, dekodira koordinate korisničkih klikova iz proširenog opterećenja grupnog zahtjeva, poziva temeljnu provjeru te u slučaju neuspjeha ili nedostataka automatski šalje novi zadatak i okvir stanja `Captcha`.

Temeljni mehanizam za CAPTCHA s česticama vidi u [captcha](https://github.com/anydb-run/api/tree/main/captcha), a pohrana sjemenki bez stanja na temelju Valkey/Redis-a vidi u [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Primjer uporabe

Uvesti u `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Montirati middleware za CAPTCHA i izdvojiti provjeru na zaštićenom RPC krajnjem bodu:

```moonbit
// Inicijalizirati temeljnu instancu CAPTCHA-e i montirati middleware (zadano presluškuje POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Unutar RPC sučelja koje zahtijeva provjeru čovjek-mašina pozvati izdvajač
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Opis sučelja

### Middleware i izdvajač

- `DEFAULT_CAPTCHA_PATH`: zadana ruta za generiranje izazova `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: najveći dopušteni broj bajtova proširenog opterećenja odgovora na klik
- `CaptchaLayer(cap, path?)`: implementira `@srv.Layer`, presreće `POST <path>`, vraća izazov kodiran u `icode` i postavlja `Cache-Control: no-store`, a istodobno RPC-u u nastavku ubrizgava backend za provjeru
- `Captcha()`: tip oznake da je CAPTCHA prošao provjeru
- `extract_captcha(ctx)`: dekodira odgovor na klik iz `ctx.captcha_answer()` i provjerava ga (provjerava se samo jednom po grupi); ako nedostaje ili provjera ne uspije, generira novi izazov i baca `Status(Captcha, ...)` s kodiranim opterećenjem

### Pomoćnici za linijski protokol i kodiranje

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: omotač tipa za sjemenku CAPTCHA-e stalne duljine od 16 bajtova
- `WireKind` / `WireRound` / `WireChallenge`: strukture linijskog protokola za izazov usklađene s `Captcha.hix` na klijentu, koje podržavaju `icode_encode()` i `icode_decode(bytes, limit?)`
- `ClickAnswer`: struktura odgovora koju šalje klijent, koja sadrži `seed` i niz koordinata `clicks`
- `encode_challenge(ch)`: pretvara `@captcha.Challenge` u `WireChallenge` i kodira ga u bajtove
- `decode_click_answer(bytes)`: dekodira odgovor klijenta i vraća `(seed, Array[@captcha.Click])`
