# hix/wire

`hix` RPC utambulisho wa protokoli ya mstari ya binary na maktaba ya uwekaji na utenganishaji wa fremu bila kukiiga data.

Hufafanua muundo wa mstari wa maombi ya jumla ya mteja `CallLi` (yakiwa na uwekaji wa `icode`) na fremu za majibu ya mtiririko ya seva `Frame`, ikiwa na uwekaji na utenganishaji wa namba zisizo na alama zenye urefu unaobadilika wa LEB128, uhusishaji wa orodha ya hali, na uthibitishaji wa mipaka ya jumla.

Utekelezaji wa upangaji wa wakati wa uendeshaji unapatikana katika [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Mfano wa matumizi

Ingiza katika `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Unda uthibitishaji wa maombi ya jumla na uweke au utenganishe fremu za majibu:

```moonbit
// Unda maitiyo ya jumla yenye data ya ziada na uthibitishe mipaka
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

// Weka kwenye muundo na upitie fremu za majibu kwa mtiririko
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Maelezo ya kiolesura

### Maombi ya jumla na data ya ziada

- `CallLi(id_li, func_li, arg_li, extra_li?)`: Maelezo ya maitiyo ya jumla yanayotumwa katika ombi moja la HTTP, hutoa uthibitishaji wa uhalali wa vigezo kupitia `icode_encode()`, `icode_decode(bytes, limit?)` na `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: Mzigo wa ziada unaoshikiliwa kwenye maombi yote ya jumla, vigezo ni `kind` na `data`
- `ExtraKind`: Orodha ya aina za data ya ziada, kwa sasa inatoa `CaptchaAnswer` na mbinu ya ubadilishaji `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`: Thabiti ya byte ya aina ya data ya ziada ya jibu la captcha
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: Vikomo vya chaguo-msingi cha idadi ya maitiyo katika jumla moja, kikomo cha urefu wa kigezo kimoja, na kikomo cha ukubwa wote wa mwili wa ombi

### Fremu za majibu na mashine ya hali

- `Frame(call_id, state, payload)`: Muundo wa fremu moja ya majibu ya RPC; muundo ni `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: Weka kwenye `Bytes` au ongeze moja kwa moja kwenye `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: Tenganisha fremu moja kuanzia ofseti iliyotajwa au rudi kipande cha mzigo bila kukiiga; rudisha nafasi ya ofseti ya fremu inayofuata
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: Tenganisha fremu zote za majibu au zipitie kwa kuita kila fremu (kama kuita kurudisha `false`, mchakato unakoma mapema)
- `State`: Orodha ya hali za fremu, ikiwa na `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`; hutoa `to_byte()`, `from_byte(b)` na `is_terminal()`
- `FrameError`: Aina ya makosa ya utenganishaji wa fremu, ikiwa na `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` na `message()`
