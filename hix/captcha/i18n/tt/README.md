# hix/captcha

`hix` RPC-серверлары өчен басу капчасы арадаш программасы һәм сызык протоколы төрләндерүе.

HTTP юллары арадаш программасы тоташтырылганнан соң `POST /captcha` биремнәрен автоматик рәвештә җибәрә, ә RPC эшкәртү функциясендә `extract_captcha` чакырылганда күп санлы сорауларның киңәйтелгән йөгеннән кулланучы басу координаталарын чыгара, аскы дәрәҗәдәге тикшерүне башкара, уңышсызлык яки мәгълүмат җитмәү очрагында яңа биремне һәм `Captcha` халәт кадрларын автоматик рәвештә җибәрә.

Аскы дәрәҗәдәге кисәкчекле капча движогы — [captcha](https://github.com/anydb-run/api/tree/main/captcha), Valkey/Redis нигезендәге халәтсез башлангыч кыйммәтләр саклау системасы — [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Куллану мисалы

`moon.pkg` эчендә кертегез:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Капча арадаш программасын тоташтырыгыз һәм яклау астындагы RPC очларында тикшерүне чыгарыгыз:

```moonbit
// Аскы дәрәҗәдәге капча экземплярын башлап җибәреп арадаш программасын тоташтыру (стандарт рәвештә POST /captcha адресын тыңлый)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Кеше-машина тикшерүен таләп иткән RPC интерфейслары эчендә чыгаргычны чакыру
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Интерфейс аңлатмасы

### Арадаш программа һәм чыгаргыч

- `DEFAULT_CAPTCHA_PATH`: чалендж булдыру өчен стандарт юл `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: басу җавабы киңәйтелгән йөгендә рөхсәт ителгән максималь байтлар саны
- `CaptchaLayer(cap, path?)`: `@srv.Layer` гамәлгә ашыра; `POST <path>` сорауларын тоткарлап `icode` белән кодланган чалендж кайтара һәм `Cache-Control: no-store` башкаруын билгели, шул ук вакытта алдагы RPC өчен тикшерү аркасын инъекцияли
- `Captcha()`: капча үтүен белдерүче тамга тибы
- `extract_captcha(ctx)`: `ctx.captcha_answer()` эченнән басу җавабын чыгарып тикшерә (бер үк пакетта бер тапкыр гына); мәгълүмат җитмәсә яки тикшерү уңышсыз булса, яңа чалендж булдырып кодланган йөк белән `Status(Captcha, ...)` хатасын ташлый

### Сызык протоколы һәм кодлау ярдәмчеләре

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: озынлыгы 16 байт булган капча башлангыч кыйммәтен төрләндерүче тип
- `WireKind` / `WireRound` / `WireChallenge`: фронтендтагы `Captcha.hix` белән туры китерелгән чалендж сызык протоколы структуралары; `icode_encode()` һәм `icode_decode(bytes, limit?)` функциясен куллана
- `ClickAnswer`: фронтенд җибәргән җавап структурасы; `seed` һәм `clicks` координаталар массивын үз эченә ала
- `encode_challenge(ch)`: `@captcha.Challenge` ны `WireChallenge` га әйләндереп байтлар рәвешендә кодлый
- `decode_click_answer(bytes)`: клиент җавабын декодлап `(seed, Array[@captcha.Click])` кайтара
