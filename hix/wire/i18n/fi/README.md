# hix/wire

`hix` RPC:n binäärisen linjaprotokollan määrittely ja nollakopiointiin perustuva kehyksien koodaus- ja -purkukirjasto.

Määrittelee asiakkaan eräpyynnön `CallLi` (`icode`-koodaus) ja palvelimen suoratoimovastauskehyksen `Frame` linjamuodon. Sisältää merkitsemättömien muuttuvanpituisten kokonaislukujen LEB128-koodauksen ja -purun, tilaenumeroiden kartoituksen sekä erärajatarkistuksen.

Aikataulun toteutus on osoitteessa [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Käyttöesimerkki

Tuodaan moduuli tiedostoon `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Eräpyynnön luominen, rajatarkistus ja vastauskehyksien koodaus/purku:

```moonbit
// Luodaan laajennustietoja sisältävä eräsoitto ja tarkistetaan rajat
let batch = @wire.CallLi(
  [1U],
  [7U],
  [b"\xaa\xbb"],
  extra_li=[@wire.CallExtra(CaptchaAnswer, b"ans")],
)
if batch.check() is None {
  let req_bytes = batch.icode_encode()
  let decoded_req = @wire.CallLi::icode_decode(req_bytes)
  ignore(decoded_req)
}

// Koodataan vastauskehykset ja käydään ne suoratoimisesti läpi
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Käyttöliittymän seloste

### Eräpyynnöt ja laajennukset

- `CallLi(id_li, func_li, arg_li, extra_li?)`: yhden HTTP-pyynnön mukana lähetettävä eräsoiton kuvaus. Tukee parametrien pätevyyden tarkistusta funktioilla `icode_encode()`, `icode_decode(bytes, limit?)` ja `check(batch_limit?, max_arg_len?, max_body_len?)`.
- `CallExtra(ExtraKind, Bytes)`: koko eräpyynnön yhteyteen liitettävä laajennusdata, jonka kentät ovat `kind` ja `data`.
- `ExtraKind`: laajennustyyppien enum, johon kuuluvat tällä hetkellä `CaptchaAnswer` ja muuntamismenetelmä `to_byte()`.
- `EXTRA_CAPTCHA_ANSWER`: CAPTCHA-vastauksen laajennustyyppiä kuvaava tavukonstantti.
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: oletusarvot yhden eräsoiton enimmäismäärälle, yhden parametrin enimmäispituudelle ja pyynnön kokonaisrungon enimmäiskokoon.

### Vastauskehykset ja tilakone

- `Frame(call_id, state, payload)`: yksittäisen RPC-vastauskehyksen rakenne, jonka muoto on `varint(call_id) | state(1B) | varint(len) | payload`.
- `Frame::encode()` / `Frame::encode_into(buf)`: koodaa kehyksen `Bytes`-tietorakenteeksi tai lisää sen suoraan `@buf.ByteBuf`-puskuun.
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: purkaa yksittäisen kehyksen annetusta siirtymästä tai luo nollakopioidun dataliuskan. Palauttaa seuraavan kehyksen siirtymän.
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: purkaa kaikki vastauskehykset tai käy ne läpi kehusittain palautuskutsulla (päätyy ennenaikaisesti, jos palautuskutsu palauttaa `false`).
- `State`: kehyksen tilojen enum, johon kuuluvat `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal` ja `MiddlewareErr`. Tarjoaa menetelmät `to_byte()`, `from_byte(b)` ja `is_terminal()`.
- `FrameError`: kehyksen purkamisvirheiden tyyppi, johon kuuluvat `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` ja menetelmä `message()`.
