# hix/wire

`hix` RPC бинарлық желілік хаттама анықтамасы және нөлдік көшіру кадр кодтау/кодтаудан шығару кітапханасы.

Клиенттің топтастырылған сұраулары `CallLi`（`icode` кодтауы）және сервердің ағындық жауап кадрлары `Frame` үшін желілік формат анықталады; ішінде таңбасыз өзгермелі ұзындықтағы LEB128 кодтау/кодтаудан шығару, күйтер enum-інің сәйкестендірілуі және топтастырылған өңдеу шекарасын тексеру бар.

Жұмыс уақытындағы диспетчерлеу іске асырылымын [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) бөлімінде қараңыз.

## Қолдану мысалы

`moon.pkg` ішінде енгізу:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Топтастырылған сұрауды құрып, тексеріп және жауап кадрларын кодтау/кодтаудан шығару:

```moonbit
// Қосымша деректері бар топтастырылған шақыруды құру және шекараны тексеру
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

// Кодтау және жауап кадрларын ағындық режимде өту
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Интерфейстерге түсіндірме

### Топтастырылған сұраулар мен кеңейтімдер

- `CallLi(id_li, func_li, arg_li, extra_li?)`: бір HTTP сұрауымен жіберілетін топтастырылған шақыру сипаттамасы; `icode_encode()`, `icode_decode(bytes, limit?)` және `check(batch_limit?, max_arg_len?, max_body_len?)` параметрлерінің заңдылығын тексеруді қолдайды
- `CallExtra(ExtraKind, Bytes)`: бүкіл топтастырылған сұрауға қосылатын кеңейтілген жүк; өрістері — `kind` және `data`
- `ExtraKind`: кеңейтім түрлерінің enum-і; қазіргі уақытта `CaptchaAnswer` және `to_byte()` түрлендіру әдісі ұсынылады
- `EXTRA_CAPTCHA_ANSWER`: капча жауабы кеңейтім түрінің байт тұрақтысы
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: бір топтастырылған шақырудың, бір параметрдің ұзындығының және жалпы сұрау денесінің стандартты шектері

### Жауап кадрлары мен күйтер автоматы

- `Frame(call_id, state, payload)`: бір RPC жауап қадрының құрылымы; форматы — `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: `Bytes` нысанына кодтау немесе тікелей `@buf.ByteBuf` буферіне қосып жазу
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: белгіленген ығысу нүктесінен бір кадрды кодтаудан шығару немесе нөлдік көшірумен жүк бөлігін алу; келесі кадрдың ығысу нүктесін қайтарады
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: барлық жауап кадрларын кодтаудан шығару немесе кадрлар бойынша колбэк арқылы өту（колбэк `false` қайтарса, өту ерте тоқтатылады）
- `State`: кадр күйтерінің enum-і; құрамына `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr` кіреді; `to_byte()`, `from_byte(b)` және `is_terminal()` әдістерін ұсынады
- `FrameError`: кадрды кодтаудан шығару қателерінің түрі; құрамына `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` және `message()` кіреді
