# hix/captcha

`hix` RPC-сервери үчүн басуу капчагынын ортоңку модулу жана сызык протоколу боюнча ороо.

HTTP жолунун ортоңку модулу байлангандан кийин `POST /captcha` суроолорунун жөнөтүүсүн автоматтык түрдө иштетет; RPC иштетүүчү функциясы `extract_captcha` функциясын чакырганда, топтомдук суроонун кеңейтилген жүгүндөн колдонуучунун баскан координаталарын чечмелеп, төмөнкү деңгээлдеги текшерүүнү чакырат; ийгиликсиз же жок болсо, жаңы суроону жана `Captcha` абалынын кадрларын автоматтык түрдө жөнөтөт.

Төмөнкү деңгээлдеги бөлүкчөлүү капчак кыймылдаткычы [captcha](https://github.com/anydb-run/api/tree/main/captcha) бөлүгүндө көрсөтүлгөн; Valkey/Redis негизиндеги абалсыз үлгү сактагычы [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) бөлүгүндө көрсөтүлгөн.

## Колдонуу мисалы

`moon.pkg` файлына киргизиңиз:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Капчак ортоңку модулуна байланып, корголгон RPC чекитинде текшерүүнү чыгарып алыңыз:

```moonbit
// Төмөнкү деңгээлдеги капчак экземплярын иштетип, ортоңку модулуна байланыңыз (дефолттуу түрдө POST /captcha дарегин угат)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Кол-компьютерди текшерүү талап кылынган RPC интерфейсинин ичинде чыгаруучуну чакырыңыз
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Интерфейс түшүндүрмөсү

### Ортоңку модулу жана чыгаруучу

- `DEFAULT_CAPTCHA_PATH`: дефолттуу чакырык түзүү жолу `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: басуу жообунун кеңейтилген жүгүндөгү эң көп уруксат берилген байт саны
- `CaptchaLayer(cap, path?)`: `@srv.Layer` интерфейсин ишке ашырат, `POST <path>` суроолорун кармап `icode` коддоштурулган чакырыкты кайтарат жана `Cache-Control: no-store` башкаруу белгисин коёт; ошондой эле төмөнкү RPC үчүн текшерүү аркасын киргизет
- `Captcha()`: капчактан өткөн белгилөөчү тип
- `extract_captcha(ctx)`: `ctx.captcha_answer()` маалыматынан басуу жообун чечмелеп, текшерет (бир топтомдо бир гана жолу текшерилет); маалымат жок болсо же текшерүү ийгиликсиз болсо, жаңы чакырык түзүп, коддоштурулган жүк менен `Status(Captcha, ...)` абалын чыгарат

### Сызык протоколу жана коддоштуруу жардамчылары

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: узундугу 16 байтка тең капчак үлгүсүн ороочу тип
- `WireKind` / `WireRound` / `WireChallenge`: фронтенддеги `Captcha.hix` менен дал келген чакырыктын сызык протоколу боюнча түзүмдөрү; `icode_encode()` жана `icode_decode(bytes, limit?)` функцияларын колдойт
- `ClickAnswer`: фронтенд жөнөткөн жооптун түзүмү; `seed` жана `clicks` координаталар массивин камтыйт
- `encode_challenge(ch)`: `@captcha.Challenge` объектисин `WireChallenge` түрүнө айландырып, байттарга коддойт
- `decode_click_answer(bytes)`: кардар тараптын жообун чечмелеп, `(seed, Array[@captcha.Click])` форматында кайтарат
