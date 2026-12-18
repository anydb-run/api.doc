# hix/wire

`hix` RPC-ийн хоёртын шугаман протоколын тодорхойлолт болон хуулалтгүй фрейм кодчлол-декодллын сан.

Захиалагчийн багц хүсэлт `CallLi`（`icode` кодчлол）болон серверийн урсгал хариу фрейм `Frame`-ийн шугаман форматад тодорхойлсон; тэмдэггүй хувьсагч урттай тоог LEB128-аар кодчлох-декодлох, төлөвийн тоон утгын зураглал, багц хяналтын заагийг дотооджуулсан.

Хэрэглээний үеийн цувааны хэрэгжилтийг [hix/core](https://github.com/anydb-run/api/tree/main/hix/core)-д харна уу.

## Хэрэглээний жишээ

`moon.pkg`-д оролцуулах:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Багц хүсэлт бүтээж шалгаж, хариу фреймийг кодчлон-декодлох:

```moonbit
// Өргөтгөсөн өгөгдөл агуулсан багц дуудлага бүтээж заагийг шалгах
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

// Кодчлон, хариу фреймүүдийг урсгал хэлбэрээр давтах
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Интерфейсийн тайлбар

### Багц хүсэлт ба өргөтгөл

- `CallLi(id_li, func_li, arg_li, extra_li?)`: Нэг HTTP хүсэлтээр дамжуулах багц дуудлагын тайлбар бөгөөд `icode_encode()`, `icode_decode(bytes, limit?)`, `check(batch_limit?, max_arg_len?, max_body_len?)` параметрийн зөв байдал шалгалтыг дэмждэг
- `CallExtra(ExtraKind, Bytes)`: Нийт багц хүсэлтэд хавсаргах өргөтгөсөн ачаа бөгөөд талбар нь `kind` ба `data`
- `ExtraKind`: Өргөтгөлийн төрлийн тоон утга бөгөөд одоогоор `CaptchaAnswer` болон `to_byte()` хөрвүүлэх аргыг санал болгож байна
- `EXTRA_CAPTCHA_ANSWER`: Хяналтын дүрсийн хариу өргөтгөлийн төрлийн байт тогтмол
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: Анхдагч нэг багц дуудлагын дээд хязгаар, нэг параметрийн уртын дээд хязгаар, нийт хүсэлтийн биеийн дээд хязгаар

### Хариу фрейм ба төлөвийн автомат

- `Frame(call_id, state, payload)`: Нэг RPC хариу фреймийн бүтэц бөгөөд формат нь `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: `Bytes` болгон кодчлох эсвэл `@buf.ByteBuf`-д шууд нэмж бичих
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: Тодорхойлсон шилжилтээс нэг фреймийг декодлох эсвэл хуулалтгүй ачааны хэсгийг авах бөгөөд дараагийн фреймийн шилжилт байрлалыг буцаана
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: Бүх хариу фреймийг декодлох эсвэл фрейм бүрээр колбэк ашиглан давтах（колбэк `false` буцаавал эрт тасарна）
- `State`: Фреймийн төлөвийн тоон утга бөгөөд `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`-ийг агуулна. `to_byte()`, `from_byte(b)`, `is_terminal()` аргуудыг санал болгоно
- `FrameError`: Фрейм декодлох алдааны төрөл бөгөөд `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)`, `message()`-ийг агуулна
