# hix/wire

`hix` RPC ikkilik chiziq protokoli ta'rifi va nol nusxalashli kadr kodlash-dekodlash kutubxonasi.

Klient to'plam so'rovi `CallLi` (`icode` kodlash) va server oqimli javob kadr `Frame` chiziq formati ta'riflanadi; ishorasiz o'zgaruvchan uzunlikdagi LEB128 butun sonlarni kodlash-dekodlash, holat enumeratsiyasini tasvirlash hamda to'plam chegaralarini tekshirish funksiyalari o'rnatilgan.

Ish vaqtida ishga tushirish implementatsiyasi [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) da ko'rsatilgan.

## Ishlatish misoli

`moon.pkg` ga kiritish:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

To'plam so'rovini shakllantirish, tekshirish va javob kadrini kodlash-dekodlash:

```moonbit
// Qo'shimcha ma'lumotlarni o'z ichiga olgan to'plamli chaqiruvni shakllantirish va chegaralarni tekshirish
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

// Kodlash va javob kadrini oqimli tarzda ko'rib chiqish
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Interfeys izohi

### To'plam so'rovlari va qo'shimchalar

- `CallLi(id_li, func_li, arg_li, extra_li?)`: bitta HTTP so'rovi orqali yuboriladigan to'plamli chaqiruv tavsifi; `icode_encode()`, `icode_decode(bytes, limit?)` hamda `check(batch_limit?, max_arg_len?, max_body_len?)` parametrlarining qonuniyligini tekshirishni qo'llab-quvvatlaydi
- `CallExtra(ExtraKind, Bytes)`: butun to'plam so'roviga qo'shiladigan qo'shimcha yuk; maydonlari `kind` va `data`
- `ExtraKind`: qo'shimcha turini ifodalovchi enumeratsiya; hozircha `CaptchaAnswer` hamda `to_byte()` konvertatsiya usuli mavjud
- `EXTRA_CAPTCHA_ANSWER`: tasdiqlash kodi javobi qo'shimcha turining bayt konstantasi
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: bitta to'plamli chaqiruvning standart chegarasi, bitta parametr uzunligining standart chegarasi va so'rov tanasining umumiy standart chegarasi

### Javob kadr va holat mashinasi

- `Frame(call_id, state, payload)`: bitta RPC javob kadrining tuzilishi; formati `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: `Bytes` ga kodlash yoki `@buf.ByteBuf` ga bevosita qo'shib yozish
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: belgilangan ofsetdan bitta kadrni yoki nol nusxalashli yuk bo'lagini dekodlash; keyingi kadrning ofsetini qaytaradi
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: barcha javob kadrini dekodlash yoki kadrma-kadr qayta chaqiruv orqali ko'rib chiqish (qayta chaqiruv `false` qaytarsa, jarayon oldindan to'xtatiladi)
- `State`: kadr holatlarining enumeratsiyasi; `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr` holatlarini o'z ichiga oladi; `to_byte()`, `from_byte(b)` va `is_terminal()` usullariga ega
- `FrameError`: kadrni dekodlash xatolari turi; `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` xatolarini hamda `message()` usulini o'z ichiga oladi
