# hix/captcha

Пасярэднік выбарковага каптчы і абгортка пратакола ліній для RPC-сервера `hix`.

Пасля падключэння пасярэдніка маршрутызацыі HTTP аўтаматычна апрацоўвае раздачу заданняў па `POST /captcha`, а пры выкліку `extract_captcha` у функцыі апрацоўкі RPC дэкодуе каардынаты клікаў карыстальніка з пашыранага загрузу пакетнага запиту, выклікае ніжняяўраўневую праверку і пры няўдачы або адсутнасці аўтаматычна раздае новае заданне і кадр стану `Captcha`.

Ніжняяўраўневый рухавік часцінавага каптчы гл. у [captcha](https://github.com/anydb-run/api/tree/main/captcha), а бязстаннае захоўванне насення на Valkey/Redis — у [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Прыклад выкарыстання

Падключыце ў `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Падключыце пасярэднік каптчы і выконвайце праверку на абароненых RPC-канчатках:

```moonbit
// Ініцыялізаваць ніжняяўраўневы экземпляр каптчы і падключыць пасярэднік (па змаўчанні слухае POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// У RPC-інтэрфейсе, які патрабуе праверкі «чалавек–робат», выклікаць экстрактар
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Апісанне інтэрфейсаў

### Пасярэднік і экстрактар

- `DEFAULT_CAPTCHA_PATH`: маршрут для генерацыі выпрабаванняў па змаўчанні `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: максімальна дазволеная колькасць байтаў у пашыраным загрузе адказу на клік
- `CaptchaLayer(cap, path?)`: рэалізуе `@srv.Layer`, перахоплівае `POST <path>`, вяртае выпрабаванне з кодам `icode` і ўстанаўлівае `Cache-Control: no-store`, адначасова ўводзячы бэкэнд праверкі для далейшых RPC-запытаў
- `Captcha()`: тып маркера праходжання каптчы
- `extract_captcha(ctx)`: дэкодуе адказ на клік з `ctx.captcha_answer()` і выконвае праверку (у адным партфелі праверка выконваецца толькі адзін раз); пры адсутнасці або няўдачы праверкі генеруе новае выпрабаванне і выкідвае `Status(Captcha, ...)` з кадыраваным загрузам

### Пратакол ліній і дапаможныя сродкі кадавання

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: тып-абгортка для насення каптчы фіксаванай даўжыні ў 16 байтаў
- `WireKind` / `WireRound` / `WireChallenge`: структуры пратаколу ліній для выпрабаванняў, узгодненыя з `Captcha.hix` на баку кліента; падтрымліваюць `icode_encode()` і `icode_decode(bytes, limit?)`
- `ClickAnswer`: структура адказу, якую падае бакавы кліент, змяшчае `seed` і масіў каардынат `clicks`
- `encode_challenge(ch)`: ператварае `@captcha.Challenge` у `WireChallenge` і кадавуе яго ў байты
- `decode_click_answer(bytes)`: дэкодуе адказ кліента і вяртае `(seed, Array[@captcha.Click])`
