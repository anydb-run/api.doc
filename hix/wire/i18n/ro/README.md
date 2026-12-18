# hix/wire

Definiția protocolului binar de linie RPC `hix` și biblioteca de codare/decodare a cadrelor fără copiere.

Definește formatul de linie pentru cererile în lot ale clientului `CallLi` (codificate cu `icode`) și pentru cadrele de răspuns în flux ale serverului `Frame`, incluzând codare/decodare LEB128 pentru numere întregi nesignate de lungime variabilă, maparea enumerărilor de stare și verificarea limitelor de procesare în lot.

Implementarea planificării la rulare este disponibilă în [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Exemplu de utilizare

Importați în `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Creați cereri în lot, efectuați verificări și codificați/decodați cadrele de răspuns:

```moonbit
// Creați o apelare în lot care include date extinse și verificați limitele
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

// Codificați și parcurgeți în flux cadrele de răspuns
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Descrierea interfețelor

### Cereri în lot și extensii

- `CallLi(id_li, func_li, arg_li, extra_li?)`: Descrierea apelărilor în lot transportate într-o singură cerere HTTP, care suportă validarea parametrilor prin `icode_encode()`, `icode_decode(bytes, limit?)` și `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: Sarcină utilitară suplimentară atașată întregii tranșe de cereri, cu câmpurile `kind` și `data`
- `ExtraKind`: Enumerare a tipurilor de extensii, care include în prezent `CaptchaAnswer` și metoda de conversie `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`: Constanta de biți pentru tipul de extensie cu răspunsul la captcha
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: Limitele implicite pentru numărul de apeluri pe tranșă, lungimea maximă a unui parametru și dimensiunea maximă a corpului total al cererii

### Cadre de răspuns și mașini de stare

- `Frame(call_id, state, payload)`: Structura unui cadru de răspuns RPC, în formatul `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: Codificarea ca `Bytes` sau scrierea directă în `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: Decodarea unui singur cadru de la un decalaj specificat sau a unei felii de date fără copiere, returnând decalajul următorului cadru
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: Decodarea tuturor cadrelor de răspuns sau parcurgerea lor prin apeluri de callback pe fiecare cadru (se oprește prematur dacă callback-ul returnează `false`)
- `State`: Enumerare a stărilor cadrelor, incluzând `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`, cu metodele `to_byte()`, `from_byte(b)` și `is_terminal()`
- `FrameError`: Tipuri de erori la decodarea cadrelor, incluzând `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` și `message()`
