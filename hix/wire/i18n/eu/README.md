# hix/wire

`hix` RPC protokolo binarioaren definizioa eta zero-copy fotograma kodeatze/deskodeatze liburutegia.

Klientuaren eskaera multzoko `CallLi` (`icode` kodeatua) eta zerbitzariaren fluxu-erantzuneko `Frame` fotgramen lineako formatua definitzen du; barnean LEB128 oso positibo luzera aldagainen kodeatze/deskodeatzea, egoera-enumerazioaren mapaketa eta prozesamendu multzokoaren muga-egiaztapena ditu.

Exekuzio-denborako programazioaren implementazioa [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) da.

## Erabilera-adibideak

`moon.pkg`-n sartu:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Eskaera multzokoaren egiaztapena sortu eta erantzun-fotogramak kodeatu/deskodeatu:

```moonbit
// Datu gehigarriak dituen deialdi multzokoa sortu eta muga egiaztatu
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

// Kodeatu eta ibili fluxuan erantzun-fotgrametan
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Interfazearen azalpena

### Eskaera multzokoak eta hedapenak

- `CallLi(id_li, func_li, arg_li, extra_li?)`: HTTP eskaera bakarrean bidaltzen den deialdi multzokoaren deskribapena; `icode_encode()`, `icode_decode(bytes, limit?)` eta `check(batch_limit?, max_arg_len?, max_body_len?)` parametroen baliozkotasuna egiaztatzeko aukera ematen du
- `CallExtra(ExtraKind, Bytes)`: eskaera multzo osoari erantsitako zama gehigarria; `kind` eta `data` atalak ditu
- `ExtraKind`: hedapen moten enumerazioa; gaur egun `CaptchaAnswer` eta `to_byte()` bihurketa-metodoa eskaintzen ditu
- `EXTRA_CAPTCHA_ANSWER`: CAPTCHA-erantzunaren hedapen motako byte-konstantea
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: deialdi multzo bakoitzaren muga lehenetsia, parametro bakoitzaren luzera maximoa eta eskaera gorputz osoaren tamaina maximoa

### Erantzun-fotogramak eta egoera-makina

- `Frame(call_id, state, payload)`: RPC erantzun-fotograma bakarraren egitura; formatua: `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: `Bytes` gisa kodeatzen du, edo zuzenean gehitzen du `@buf.ByteBuf` barrura
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: desplazamendu jakin batetik deskodeatzen du fotograma bakarra edo zero-copy zama-eremuaren zatiketa; hurrengo fotgramaren desplazamendua itzultzen du
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: erantzun-fotograma guztiak deskodeatzen ditu, edo fotograma bakoitzaren arabera funtzioa deitzen du (deialdiak `false` itzultzen duenean, prozesamendua goiz amaitzen da)
- `State`: fotgramaren egoera-enumerazioa; `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal` eta `MiddlewareErr` ditu; `to_byte()`, `from_byte(b)` eta `is_terminal()` metodoak eskaintzen ditu
- `FrameError`: fotograma deskodeatzearen erroen mota; `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` eta `message()` barne hartzen ditu
