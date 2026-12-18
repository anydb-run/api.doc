# hix/captcha

`hix` RPC сервер рүү чиглэсэн дэлгэнэлтийн баталгаажуулалтын дундын программ болон шугаман протоколын багцлалт.

HTTP замын дундын програмыг холбосны дараа `POST /captcha` асуултыг автоматаар илгээнэ, RPC боловсруулах функц `extract_captcha`-г дуудах үед олон хүсэлтийн өргөтгөсөн ачааллаас хэрэглэгчийн дэлгэнэлтийн координатыг тайлж, доод түвшний шалгалтыг дуудна. Алдаа гарсан эсвэл өгөгдөл дутсан тохиолдолд шинэ асуулт болон `Captcha` төлөвийн хүрээг автоматаар илгэнэ.

Доод түвшний бөөмжлөл баталгаажуулалтын хөдөлгүүрийг [captcha](https://github.com/anydb-run/api/tree/main/captcha)-аас, Valkey/Redis дээр суурилсан төлөвгүй үрийн хадгалалтыг [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk)-аас харна уу.

## Хэрэглээний жишээ

`moon.pkg`-д оруулна:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Баталгаажуулалтын дундын програмыг холбож, хамгаалалттай RPC төгсгөлд шалгалтыг гүйцэтгэнэ:

```moonbit
// Доод түвшний баталгаажуулалтын экземпляр эхлүүлж, дундын програмыг холбосно (газарын POST /captcha руу чиглэнэ)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Хүний-машины шалгалт шаардлагатай RPC интерфейс дотор тайлагчийг дуудна
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Интерфейсийн тайлбар

### Дундын программ болон тайлагч

- `DEFAULT_CAPTCHA_PATH`: Асуулт үүсгэх замаар дамжих зайн утга `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: Дэлгэнэлтийн хариуны өргөтгөсөн ачааллын зөвшөөрөгдөх хамгийн их байт тоо
- `CaptchaLayer(cap, path?)`: `@srv.Layer`-ийг хэрэгжүүлж, `POST <path>` хүсэлтийг хааж, `icode` кодоор энкодолдсон асуултыг буцааж `Cache-Control: no-store` тохируулга тавина, мөн доодын RPC-д шалгалтын ар талын системийг оруулна
- `Captcha()`: Баталгаажуулалт амжилттай болсон тэмдгийн төрөл
- `extract_captcha(ctx)`: `ctx.captcha_answer()`-аас дэлгэнэлтийн хариуг тайлж шалгана (нэг багцад зөвхөн нэг удаа шалгана); өгөгдөл дутсан эсвэл шалгалт бүтэлгүйтсэн тохиолдолд шинэ асуулт үүсгэж, кодчилсон ачаалал бүхий `Status(Captcha, ...)` алдаа гаргана

### Шугаман протокол болон кодчлолын туслахууд

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: Тогтмол 16 бай
- `WireKind` / `WireRound` / `WireChallenge`: Фронтын `Captcha.hix`-тэй нийцсэн сорилын шугамын протоколын бүтэц, `icode_encode()` болон `icode_decode(bytes, limit?)`-ийг дэмждэг
- `ClickAnswer`: Фронтоос илгээсэн хариуны бүтэц, `seed` болон `clicks` координатын массивыг агуулна
- `encode_challenge(ch)`: `@captcha.Challenge`-ийг `WireChallenge` болгон хувиргаж, байт руу кодчилно
- `decode_click_answer(bytes)`: Үйлчлүүлэгчийн хариуг задлаж, `(seed, Array[@captcha.Click])` буцаана
