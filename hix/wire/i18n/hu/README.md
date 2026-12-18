# hix/wire

`hix` RPC bináris protokolldefiníció és nullakopírozásos keretkódoló- és -dekódolókönyvtár.

Definiálja az ügyfél tömeges kéréseit (`CallLi`, `icode`-kódolás), valamint a szerver folyamatos válaszkereteinek (`Frame`) protokollformátumát; beépített támogatást kínál az előjelet nem tartalmazó, változó hosszúságú LEB128-as egészszámok kódolásához és dekódolásához, az állapotok enumerációs leképezéséhez, valamint a tömegesítési határok ellenőrzéséhez.

A futásidőbeli ütemezés megvalósítása itt található: [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Használati példa

Importálás a `moon.pkg` fájlban:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Tömeges kérés létrehozása, ellenőrzése és válaszkeretek kódolása illetve dekódolása:

```moonbit
// Tömeges hívás létrehozása bővítményadatokkal, valamint a határok ellenőrzése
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

// A válaszkeretek kódolása és folyamatos végigjárása
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Interfészleírás

### Tömeges kérések és bővítmények

- `CallLi(id_li, func_li, arg_li, extra_li?)`: egyetlen HTTP-kérésben továbbított tömeges hívásleírás; támogatja az `icode_encode()` és az `icode_decode(bytes, limit?)` függvényeket, valamint a `check(batch_limit?, max_arg_len?, max_body_len?)` paraméter-érvényességi ellenőrzést.
- `CallExtra(ExtraKind, Bytes)`: az egész tömeges kéréshez csatolt bővítményterhelet; mezői `kind` és `data`.
- `ExtraKind`: a bővítménytípusok enumerációja; jelenleg a `CaptchaAnswer` típus és a `to_byte()` konverziós módszer érhető el.
- `EXTRA_CAPTCHA_ANSWER`: a CAPTCHA-válasz bővítménytípusának byte-állandója.
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: az egy tömeges hívás alapértelmezett felső határa, az egy paraméter alapértelmezett maximális hossza, valamint az egész kérés testének alapértelmezett maximális mérete.

### Válaszkeretek és állapotgép

- `Frame(call_id, state, payload)`: egyetlen RPC-válaszkeret struktúrája; formátuma: `varint(call_id) | state(1B) | varint(len) | payload`.
- `Frame::encode()` / `Frame::encode_into(buf)`: kódolás `Bytes` típusú adattá, illetve közvetlen hozzáírás a `@buf.ByteBuf` tárolóba.
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: egyetlen keret dekódolása a megadott eltolástól, illetve nullakopírozásos terhelet-szelet létrehozása; visszaadja a következő keret eltolását.
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: az összes válaszkeret dekódolása, illetve keretenkénti iteráció visszahívási függvénnyel (a visszahívás `false` értéke esetén az iteráció idő előtt leáll).
- `State`: a keretek állapotait leíró enumeráció; tartalmazza az `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal` és `MiddlewareErr` értékeket; továbbá biztosítja a `to_byte()`, `from_byte(b)` és `is_terminal()` módszereket.
- `FrameError`: a keretdekódolási hibák típusa; tartalmazza a `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` hibákat, valamint a `message()` módszert.
