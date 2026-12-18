# hix/captcha

`hix` RPC серверіне арналған таңдау арқылы тексеретін капча ортақ модулі мен желілік протокол қаптауы.

HTTP жолдарының ортақ модулін орнатқаннан кейін `POST /captcha` сұрақтарын жіберуді автоматты түрде өңдейді; RPC өңдеу функциясы `extract_captcha`-ны шақырғанда, топтастырылған сұраулардың кеңейтілген жүгінен пайдаланушының басып өткен координаттарын шешіп алады, төменгі деңгейлі тексеруді іске қосып, сәтсіздік немесе деректердің жоқтығы жағдайында жаңа сұрақ пен `Captcha` күй фреймін автоматты түрде жібереді.

Төменгі деңгейлі бөлшектер капча қозғалтқышына [captcha](https://github.com/anydb-run/api/tree/main/captcha) сілтемесі арқылы қараңыз; Valkey/Redis негізіндегі күйсіз бастапқы деректер сақтау жүйесіне [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) сілтемесі арқылы қараңыз.

## Қолдану мысалы

`moon.pkg` файлына енгізу:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Капча ортақ модулін орнатып, қорғалған RPC нүктесінде тексеруді алу:

```moonbit
// Төменгі деңгейлі капча нұсқасын бастапқы күйге келтіріп, ортақ модульді орнату (белгіленген бойынша POST /captcha сұрауларын қабылдайды)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Адам мен машина арасындағы тексеру қажет RPC интерфейстерінің ішінде алушыны шақыру
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Интерфейстерге қатысты түсіндірме

### Ортақ модуль және алушы

- `DEFAULT_CAPTCHA_PATH`: белгіленген сын жасау жолы — `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: басып өту жауабының кеңейтілген жүгінде рұқсат етілетін ең көп байт саны
- `CaptchaLayer(cap, path?)`: `@srv.Layer` интерфейсін жүзеге асырады; `POST <path>` сұрауларын бөгеп, `icode` кодталған сын қайтарады және `Cache-Control: no-store` белгісін қояды, сондай-ақ төмендегі RPC үшін тексеру бэкендін енгізеді
- `Captcha()`: капчаның өткенін білдіретін тип
- `extract_captcha(ctx)`: `ctx.captcha_answer()` деректерінен басып өту жауабын шешіп алып, тексереді (бір топтамада тек бір рет); деректер болмаса немесе тексеру сәтсіз болса, жаңа сын жасап, кодталған жүгі бар `Status(Captcha, ...)` қатесін тастайды

### Желілік протокол және кодтау көмекшілері

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: ұзындығы 16 байт болатын капча бастапқы деректерін қаптаушы тип
- `WireKind` / `WireRound` / `WireChallenge`: алдыңғы жақтағы `Captcha.hix` интерфейсімен үйлесімді сынның желілік протокол құрылымы; `icode_encode()` және `icode_decode(bytes, limit?)` функцияларын қолдайды
- `ClickAnswer`: алдыңғы жақтан жіберілетін жауап құрылымы; `seed` және `clicks` координаталар массивін қамтиды
- `encode_challenge(ch)`: `@captcha.Challenge` нысанын `WireChallenge` нысанына айналдырып, байттарға кодтайды
- `decode_click_answer(bytes)`: клиент жауабын шешіп алып, `(seed, Array[@captcha.Click])` нысанын қайтарады
