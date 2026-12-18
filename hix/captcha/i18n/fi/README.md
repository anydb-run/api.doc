# hix/captcha

`hix`-RPC-palvelun napsautuskoodivarmistuksen välitysohjelma ja linjaprotokollakapselointi.

Kun HTTP-reittien välitysohjelma on liitetty, käsitellään automaattisesti `POST /captcha`-pyyntöjen haasteiden jakelu. Kun RPC-käsittelytoiminto kutsuu `extract_captcha`-toimintoa, käyttäjän napsautuskoordinaatit purretaan massapyynnön laajennetusta kuormasta, alustason tarkistus suoritetaan ja uudeksi haasteeksi sekä `Captcha`-tilakehykseksi siirrytään automaattisesti tarkistuksen epäonnistuessa tai tietojen puuttuessa.

Alustason hiukkaskoodivarmistusmoottori: [captcha](https://github.com/anydb-run/api/tree/main/captcha). Valkey/Redis-pohjainen tilaton siementen tallennus: [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Käyttöesimerkki

Tuonti `moon.pkg`-tiedostoon:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Koodivarmistuksen välitysohjelman liittäminen ja tarkistuksen purkaminen suojatussa RPC-päätepisteessä:

```moonbit
// Alustetaan alustason koodivarmistusinstanssi ja liitetään välitysohjelma (oletus: kuuntelee POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Kutsutaan purkajaa ihmisen ja koneen erotustarkistusta vaativan RPC-liittymän sisällä
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Liittymäseloste

### Välitysohjelma ja purkaja

- `DEFAULT_CAPTCHA_PATH`: Oletusarvoinen haasteen luontireitin polku `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: Napsautusvastauksen laajennetun kuorman enimmäissallittu tavumäärä
- `CaptchaLayer(cap, path?)`: Toteuttaa `@srv.Layer`-rajapinnan, poimii `POST <path>`-pyynnöt ja palauttaa `icode`-koodatun haasteen sekä asettaa `Cache-Control: no-store`-otsikon ja syöttää alajuoksun RPC:lle tarkistusbackendin
- `Captcha()`: Koodivarmistuksen läpäisyä merkitsevä tyyppi
- `extract_captcha(ctx)`: Purkaa napsautusvastauksen `ctx.captcha_answer()`-toiminnosta ja tarkistaa sen (sama erä tarkistetaan vain kerran); jos vastaus puuttuu tai tarkistus epäonnistuu, luodaan uusi haaste ja heitetään `Status(Captcha, ...)`-tila koodatun kuorman kera

### Linjaprotokolla ja koodausavustukset

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: Kiinteän 16 tavun koodivarmistussiemenen pakkaustyyppi
- `WireKind` / `WireRound` / `WireChallenge`: Etupuolen `Captcha.hix`:n kanssa sopusoinnussa olevat haasteen linjaprotokollan rakenteet, joissa tuetaan toimintoja `icode_encode()` ja `icode_decode(bytes, limit?)`
- `ClickAnswer`: Etupuolen lähettämän vastauksen rakenne, joka sisältää `seed`-siemenen ja `clicks`-napsautuskoordinaattitaulukon
- `encode_challenge(ch)`: Muuntaa `@captcha.Challenge`-olion `WireChallenge`-rakenteeksi ja koodaa sen byteiksi
- `decode_click_answer(bytes)`: Purkaa asiakkaan lähettämän vastauksen ja palauttaa `(seed, Array[@captcha.Click])`-parin
