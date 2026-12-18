# hix/wire

Përkufizimi i protokollit binar të linjës RPC për `hix` dhe biblioteka e kodimit/dekodimit të kuadrove pa kopjim.

Përkufizon formatin e linjës për kërkesat në grumbull të klientit `CallLi` (me kodim `icode`) dhe kuadrot e përgjigjeve me rrjedhë të serverit `Frame`; përfshin kodimin/dekodimin e numrave të plotë pa shenjë me gjatësi të ndryshueshme LEB128, hartimin e enumeratave të gjendjeve dhe verifikimin e kufijve të përpunimit në grumbull.

Zbatimi i programimit në kohën e ekzekutimit shihet te [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Shembull përdorimi

Importojeni në `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Krijoni verifikimin e kërkesave në grumbull dhe kodoni/dekodoni kuadrot e përgjigjeve:

```moonbit
// Krijoni thirrje në grumbull me të dhëna të zgjeruara dhe verifikoni kufijtë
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

// Kodoni dhe përcillni rrjedhshëm kuadrot e përgjigjeve
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Përshkrimi i ndërfaqes

### Kërkesat në grumbull dhe zgjerimet

- `CallLi(id_li, func_li, arg_li, extra_li?)`: përshkrimi i thirrjeve në grumbull që përcillet në një kërkesë të vetme HTTP; mbështet verifikimin e ligjshmërisë së parametrave me `icode_encode()`, `icode_decode(bytes, limit?)` dhe `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: ngarkesë e zgjeruar e bashkëngjitur të gjithë kërkesës në grumbull; fushat janë `kind` dhe `data`
- `ExtraKind`: enumeratë e llojeve të zgjerimeve; aktualisht ofron `CaptchaAnswer` dhe metodën e shndërrimit `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`: konstante byte për llojin e zgjerimit me përgjigjen e kodit të verifikimit
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: kufijtë parazgjedhur për numrin e thirrjeve në një grumbull, gjatësinë maksimale të një parametri dhe madhësinë maksimale të trupit të kërkesës

### Kuadrot e përgjigjeve dhe makina shtetërore

- `Frame(call_id, state, payload)`: struktura e një kuadri të vetëm të përgjigjes RPC; formati është `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: kodon në `Bytes` ose e shton drejtpërdrejt në `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: dekonodon një kuadër nga zhvendosja e caktuar ose kthejnë një feta të ngarkesës pa kopjim; kthejnë zhvendosjen e kuadrit pasues
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: dekonodon të gjitha kuadrot e përgjigjeve ose i përcjellin me thirrje kthimorje për çdo kuadër (ndalon herët nëse kthimorja kthen `false`)
- `State`: enumeratë e gjendjeve të kuadrit, duke përfshirë `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`; ofron `to_byte()`, `from_byte(b)` dhe `is_terminal()`
- `FrameError`: lloji i gabimeve të dekodimit të kuadrit, duke përfshirë `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` dhe `message()`
