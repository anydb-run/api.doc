# hix/wire

`hix` skilgreining á tvíundar-línuprótóli fyrir RPC og bókasafn fyrir kóðun og afkóðun ramma án gagnaeftirbirtingar.

Skilgreinir línuskiptingar fyrir hópförbeiðnir viðskiptavinarins `CallLi` (`icode`-kóðun) og streymdar svareyðslur serverins `Frame`, ásamt innbyggðri kóðun og afkóðun ómerktra breytilegra heiltalna með LEB128, kortun á ástandsupptalningar og sannprófun á mörkum hópa.

Útfærsla á keyrslutímaáætlun er að finna í [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Notkunardæmi

Innleiðið í `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Búið til hópförbeiðnir, sannprófið þær og kóðið/afkóðið svareyðslur:

```moonbit
// Búið til hópförbeiðnir með viðbótargögnum og sannprófið mörkin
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

// Kóðið og farið yfir svareyðslur í streymi
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Skýring á viðmótum

### Hópförbeiðnir og viðbótargögn

- `CallLi(id_li, func_li, arg_li, extra_li?)`: Lýsing á hópaskörum sem sendar eru í einni HTTP-förbeiðni; styður `icode_encode()`, `icode_decode(bytes, limit?)` og sannprófun á gildi stika með `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: Viðbótarbörur sem fylgir allri hópförbeiðninni; reitirnir eru `kind` og `data`
- `ExtraKind`: Uppalning fyrir gerðir viðbótargagna; núna eru tiltækar `CaptchaAnswer` og breytiaðferðin `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`: Bajtastandgildi fyrir gerð viðbótarinnar með svari af staðfestingarmynd
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: Sjálfgefin hámark fyrir fjölda skalla í hverjum hópi, hámarkslengd einstaks stika og heildarstærð beiðnilykils

### Svareyðslur og ástandsvél

- `Frame(call_id, state, payload)`: Gerð fyrir eina RPC-svareyðslu, á forminu `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: Kóðar sem `Bytes` eða bætir beint við í `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: Afkóðar eina eyðslu frá tiltekinni hliðrun eða býr til núllbirtingarsneið af gögnunum og skilar hliðrun næstu eyðslu
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: Afkóðar allar svareyðslur eða fer yfir þær með afturkalli fyrir hverja eyðslu (afturkallið hættir ferlinu ef það skilar `false`)
- `State`: Uppalning fyrir ástand eyðslu, með `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal` og `MiddlewareErr`; býður einnig upp á `to_byte()`, `from_byte(b)` og `is_terminal()`
- `FrameError`: Gerð fyrir villur við afkóðun eyðslu, þar á meðal `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` og `message()`
