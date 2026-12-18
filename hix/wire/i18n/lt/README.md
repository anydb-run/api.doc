# hix/wire

`hix` RPC dvejetainio protokolo specifikacija ir nulinio kopijavimo kadrų kodavimo bei dekodavimo biblioteka.

Apibrėžia kliento masinių užklausų `CallLi` (`icode` kodavimas) ir serverio srautinių atsakymo kadrų `Frame` protokolo formatą; integruotas neneigiamų kintamojo ilgio skaičių LEB128 kodavimas ir dekodavimas, būsenų enumeracijų atvaizdavimas bei masinių operacijų ribų patikra.

Laikmenos tvarkymo realizacija pateikta [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Naudojimo pavyzdys

Pridėkite `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Sukurkite masinės užklausos patikrą ir koduokite bei dekoduokite atsakymo kadrus:

```moonbit
// Sukurkite masinį iškvietimą su papildomais duomenimis ir patikrinkite ribas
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

// Koduokite ir srautiškai iteruokite atsakymo kadrus
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Sąsajos aprašymas

### Masinės užklausos ir papildomi duomenys

- `CallLi(id_li, func_li, arg_li, extra_li?)`: vienoje HTTP užklausoje siunčiamas masinio iškvietimo aprašymas; palaiko parametrų teisėtumo patikrą su `icode_encode()`, `icode_decode(bytes, limit?)` ir `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: visai masinei užklausai pridedamas papildomas naudingasis krovinys, kurio laukai yra `kind` ir `data`
- `ExtraKind`: papildomų duomenų tipų enumeracija; šiuo metu pateikiami `CaptchaAnswer` ir konvertavimo metodas `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`: variklio patvirtinimo atsakymo papildomo duomenų tipo baito konstanta
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: numatytosios vienos masinės operacijos riba, vieno parametro ilgio riba ir bendra užklausos kūno riba

### Atsakymo kadrai ir būsenų mašina

- `Frame(call_id, state, payload)`: vieno RPC atsakymo kadro struktūra; formatas: `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: koduoja į `Bytes` arba tiesiogiai įrašo į `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: dekoduoja vieną kadrą nuo nurodyto poslinkio arba nulinio kopijavimo naudingosios apkrovos pjūvį ir grąžina kito kadro poslinkį
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: dekoduoja visus atsakymo kadrus arba iteruoja juos, kviesdamas funkciją kiekvienam kadrai (jei funkcija grąžina `false`, iteracija nutraukiama)
- `State`: kadrų būsenų enumeracija, apimanti `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`; pateikiami metodai `to_byte()`, `from_byte(b)` ir `is_terminal()`
- `FrameError`: kadro dekodavimo klaidų tipas, apimantis `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` ir `message()`
