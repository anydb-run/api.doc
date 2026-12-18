# hix/wire

`hix` pênaseya protokola xetê binary ya RPC û pirtûka kodkirin/vekodkirina çarçoveyan bê kopîkirin e.

Formata xetê ji bo daxwazên komî yên xerîdar `CallLi` (kodkirina `icode`) û çarçoveyên bersiva herikbar ên aliyê serverê `Frame` diyar dike; di hundirê xwe de kodkirin/vekodkirina hejmarên tam ên bênîşan ên dirêjahiya guhêrbar LEB128, nexşandina enumerasyonên rewşan û kontrolkirina sînorên komkirinê dihewîne.

Ji bo pêkanîna birêvebirina dema pêkanînê, binêre [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Mînaka bikaranînê

Di `moon.pkg` de bide navxistin:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Daxwazên komî ava bike, kontrol bike û çarçoveyên bersivê bike kode/vekode:

```moonbit
// Daxwaza komî ya bi daneyên berfireh ava bike û sînoran kontrol bike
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

// Bixwe bike kode û bi awayê herikbar çarçoveyên bersivê bigere
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Şiroveya navgînan

### Daxwazên komî û berfirehkirin

- `CallLi(id_li, func_li, arg_li, extra_li?)`: danasîna daxwazên komî ye ku di daxwazeke HTTP ya yekcarî de tê hilgirtin; ji bo kontrolkirina qanûnîbûna parametreyan `icode_encode()`, `icode_decode(bytes, limit?)` û `check(batch_limit?, max_arg_len?, max_body_len?)` piştgirî dike
- `CallExtra(ExtraKind, Bytes)`: barê berfireh e ku li ser hemû daxwazên komî tê zêdekirin; qadên wê `kind` û `data` ne
- `ExtraKind`: enumerasyona cureyên berfirehkirinê ye; niha `CaptchaAnswer` û rêbaza veguherandinê ya `to_byte()` pêşkêş dike
- `EXTRA_CAPTCHA_ANSWER`: sabîteke byte ya cureya berfirehkirina bersiva captcha-yê ye
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: bi rêzê sînorê herî zêde yê daxwazên yek komê, sînorê herî zêde yê dirêjahiya yek parametre û sînorê herî zêde yê laşê daxwazê ne

### Çarçoveyên bersivê û makîneya rewşan

- `Frame(call_id, state, payload)`: avahiya yek çarçoveya bersiva RPC-yê ye; format wê `varint(call_id) | state(1B) | varint(len) | payload` e
- `Frame::encode()` / `Frame::encode_into(buf)`: çarçoveyê dike `Bytes` an rasterast li `@buf.ByteBuf` dinivîse
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: ji cihê destpêkê yê diyarkirî yek çarçoveyê vekod bike an jî parçeyek daneyan bê kopîkirin; cihê destpêkê yê çarçoveya din vedigerîne
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: hemû çarçoveyên bersivê vekod bike an jî li gorî her çarçoveyê fonksiyoneke paşvebixwe bimeşîne (heke paşvebixwe `false` vegerîne, pêvajoyê zû bi dawî bixe)
- `State`: enumerasyona rewşên çarçoveyê ye; `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal` û `MiddlewareErr` dihewîne û rêbazên `to_byte()`, `from_byte(b)` û `is_terminal()` pêşkêş dike
- `FrameError`: cureyê xeletiyên vekodina çarçoveyê ye; `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` û `message()` dihewîne
