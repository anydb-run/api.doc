# hix/wire

`hix` RPC-ის ბინარული ხაზის პროტოკოლის განსაზღვრა და ნულის კოპირების ჩარჩოების კოდირებისა და დეკოდირების ბიბლიოთეკა.

განსაზღვრავს კლიენტის მასობრივი მოთხოვნის `CallLi` (`icode` კოდირებით) და სერვერის ნაკადური პასუხის ჩარჩოს `Frame` ხაზის ფორმატს; შეიცავს უნიშნოს ცვლადიგრძნის მთელ რიცხვების LEB128 კოდირებასა და დეკოდირებას, მდგომარეობის ენუმერაციის მატჩინგს და მასობრივი დამუშავების საზღვრების შემოწმებას.

რუნტაიმის დისპეტჩინგის განხორციელება ნახეთ [hix/core](https://github.com/anydb-run/api/tree/main/hix/core)-ში.

## გამოყენების მაგალითი

`moon.pkg`-ში შემოიტანება:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

მასობრივი მოთხოვნის აგება, შემოწმება და პასუხის ჩარჩოების კოდირება/დეკოდირება:

```moonbit
// მასობრივი გამოძახების აგება დამატებითი მონაცემებით და საზღვრების შემოწმება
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

// კოდირება და პასუხის ჩარჩოების ნაკადური გასვლა
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## ინტერფეისის აღწერა

### მასობრივი მოთხოვნები და დამატებები

- `CallLi(id_li, func_li, arg_li, extra_li?)`: ერთი HTTP მოთხოვნის სიმღერით გადასაცემი მასობრივი გამოძახების აღწერა; მხარდაჭერს `icode_encode()`, `icode_decode(bytes, limit?)` და `check(batch_limit?, max_arg_len?, max_body_len?)` პარამეტრების კანონიერების შემოწმებას
- `CallExtra(ExtraKind, Bytes)`: მთელ მასაზე დამატებული დამატებითი ტვირთი; ველებია `kind` და `data`
- `ExtraKind`: დამატების ტიპის ენუმერაცია; ამჟამად მოწოდებულია `CaptchaAnswer` და `to_byte()` გარდაქმნის მეთოდი
- `EXTRA_CAPTCHA_ANSWER`: კაპჩას პასუხის დამატების ტიპის ბაიტური მუდმივა
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: ნაგულისხმევი მასის ზღვარი, ერთი პარამეტრის სიგრძის ზღვარი და მოთხოვნის სხეულის საერთო ზღვარი

### პასუხის ჩარჩოები და მდგომარეობათა ავტომატი

- `Frame(call_id, state, payload)`: ერთი RPC პასუხის ჩარჩოს სტრუქტურა; ფორმატია `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: კოდირება `Bytes`-ად ან პირდაპირი დამატებითი ჩაწერა `@buf.ByteBuf`-ში
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: ერთი ჩარჩოს დეკოდირება მითითებული ოფსეტიდან ან ნულის კოპირების ტვირთის სლაისი; აბრუნებს შემდეგი ჩარჩოს ოფსეტს
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: ყველა პასუხის ჩარჩოს დეკოდირება ან ჩარჩოს მიხედვით კოლბეკით გასვლა (თუ კოლბეკი აბრუნებს `false`-ს, გასვლა წინასწარ წყდება)
- `State`: ჩარჩოს მდგომარეობის ენუმერაცია, შეიცავს `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`; მოწოდებულია `to_byte()`, `from_byte(b)` და `is_terminal()`
- `FrameError`: ჩარჩოს დეკოდირების შეცდომის ტიპი, შეიცავს `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` და `message()`
