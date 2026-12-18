# hix/wire

`hix` definicija binarnog linijskog protokola za RPC i biblioteka za kodiranje/dekodiranje okvira bez kopiranja.

Definira linijski format za grupne zahtjeve klijenta `CallLi` (kodiranje `icode`) i okvire strujnog odgovora servera `Frame`, s ugrađenim kodiranjem/dekodiranjem LEB128 bez znakova varijabilne duljine, preslikavanjem niza stanja i provjerom granica grupiranja.

Implementacija raspoređivanja tijekom izvršavanja: pogledajte [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Primjer upotrebe

Uvesti u `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Izgraditi provjeru grupnog zahtjeva te kodirati/dekodirati okvire odgovora:

```moonbit
// Izgraditi grupni poziv s proširenim podacima i provjeriti granice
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

// Kodirati i iterativno proći kroz okvire odgovora
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Opis sučelja

### Grupni zahtjevi i proširenja

- `CallLi(id_li, func_li, arg_li, extra_li?)`: opis grupnih poziva koji se šalju u jednom HTTP zahtjevu; podržava provjeru valjanosti parametara `icode_encode()`, `icode_decode(bytes, limit?)` i `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: dodatno korisno opterećenje koje se pridodaje cijelom grupu zahtjeva; polja su `kind` i `data`
- `ExtraKind`: enumeracija tipova proširenja; trenutačno nudi `CaptchaAnswer` i metodu pretvorbe `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`: konstanta bajta za tip proširenja s odgovorom na CAPTCHA
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: zadane vrijednosti za maksimalni broj poziva po grupi, maksimalnu duljinu pojedinog parametra i ukupnu veličinu tijela zahtjeva

### Okviri odgovora i konačni automat

- `Frame(call_id, state, payload)`: struktura pojedinog okvira RPC odgovora; format je `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: kodira u `Bytes` ili izravno dopisuje u `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: dekodira jedan okvir s navedenog pomaka ili izrađuje presjek korisnog opterećenja bez kopiranja; vraća pomak do sljedećeg okvira
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: dekodira sve okvire odgovora ili iterativno prolazi kroz njih pozivom funkcije po okviru (prekid ako funkcija vrati `false`)
- `State`: enumeracija stanja okvira; obuhvaća `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`; nudi `to_byte()`, `from_byte(b)` i `is_terminal()`
- `FrameError`: tip pogreške pri dekodiranju okvira; obuhvaća `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` i `message()`
