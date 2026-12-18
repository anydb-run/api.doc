# hix/captcha

`hix` RPC-serveri jaoks mõeldud klõpsukinnituskoodi vahetarkvara ja liiniprotokolli pakend.

Pärast HTTP-ruteeringu vahetarkvara kinnitamist töödeldakse automaatselt `POST /captcha` päringuid ja saadetakse ülesandeid; kui RPC-töötlusfunktsioon kutsub `extract_captcha`, dekodeeritakse partii päringu laiendatud andmestikust kasutaja klõpsukoordinaadid, kutsutakse allpool asuvat kontrolli ning kontrolli ebaõnnestumise või andmete puudumise korral saadetakse automaatselt uus ülesanne ja `Captcha` olekuram.

Algtaseme osakeste kinnituskoodi mootor on aadressil [captcha](https://github.com/anydb-run/api/tree/main/captcha), Valkey/Redis-põhine olekuta seemne salvestus aadressil [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Kasutusnäide

`moon.pkg`-s import:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Kinnituskoodi vahetarkvara kinnitamine ja kaitstud RPC-lõpptõugu juures kontrolli dekodeerimine:

```moonbit
// Algtaseme kinnituskoodi instantsi alustamine ja vahetarkvara kinnitamine (vaikimisi kuulates POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Inim-masinakontrolli vajavate RPC-liidesete sees tõmbaja kutsumine
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Liidesekirjeldus

### Vahetarkvara ja tõmbaja

- `DEFAULT_CAPTCHA_PATH`: vaikimisi väljakutse loomise marsruut `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: klõpsuvastuse laiendatud andmestiku lubatud maksimaalne baitide arv
- `CaptchaLayer(cap, path?)`: rakendab `@srv.Layer`, püüab `POST <path>` päringud, tagastab `icode`-koodiga väljakutse ja seadistab `Cache-Control: no-store`, samal ajal süstides allpool asuvatele RPC-teenustele kontrolli tagasüsteemi
- `Captcha()`: kinnituskoodi läbimärkuse tüüp
- `extract_captcha(ctx)`: dekodeerib `ctx.captcha_answer()`-st klõpsuvastuse ja kontrollib seda (samas partii korral kontrollitakse ainult üks kord); andmete puudumise või kontrolli ebaõnnestumise korral luuakse uus väljakutse ja väljutatakse kooditud andmestikuga `Status(Captcha, ...)`

### Liiniprotokoll ja kodeerimisabivahendid

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: kindla pikkusega 16-baidine kinnituskoodi seemne pakendustüüp
- `WireKind` / `WireRound` / `WireChallenge`: esitluspoole `Captcha.hix`-ga kooskõlas olevad väljakutse liiniprotokolli struktuurid, mis toetavad `icode_encode()` ja `icode_decode(bytes, limit?)`
- `ClickAnswer`: esitluspoole esitatud vastuse struktuur, mis sisaldab `seed`-i ja `clicks`-koordinaatide massiivi
- `encode_challenge(ch)`: teisendab `@captcha.Challenge` kuju `WireChallenge` ja kodeerib baididena
- `decode_click_answer(bytes)`: dekodeerib kliendi vastuse ja tagastab `(seed, Array[@captcha.Click])`
