# hix/captcha

Paspaudimo patvirtinimo tarpinis komponentas ir linijinio protokolo įpakavimas, skirtas `hix` RPC serveriui.

Pritvirtinus HTTP maršrutų tarpinį komponentą, automatiškai apdorojamas `POST /captcha` uždavinių išsiuntimas, o RPC apdorojimo funkcijai iškviečiant `extract_captcha` iš partinės užklausos papildomos naudingosios apkrovos iššifruojami naudotojo paspaudimų koordinatės, iškviečiamas žemesnio lygio patvirtinimas ir, jam nepavykus arba duomenims trūkstant, automatiškai išsiunčiamas naujas uždavinys bei `Captcha` būsenos kadras.

Žemesnio lygio dalelių patvirtinimo variklis – [captcha](https://github.com/anydb-run/api/tree/main/captcha), o Valkey/Redis pagrįstas būsena nepriklausomas sėklų saugojimas – [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Naudojimo pavyzdys

Įtraukti į `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Pritvirtinti patvirtinimo tarpinį komponentą ir saugomame RPC galiniame taške išgauti patvirtinimą:

```moonbit
// Inicializuoti žemesnio lygio patvirtinimo instanciją ir pritvirtinti tarpinį komponentą (numatytasis klausymasis – POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// RPC sąsajoje, kuriai reikia žmogaus ir mašinos patvirtinimo, iškviekti išgaviklį
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Sąsajos aprašymas

### Tarpinis komponentas ir išgaviklis

- `DEFAULT_CAPTCHA_PATH`: numatytasis iššūkio generavimo maršruto kelias `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: didžiausias leistinas paspaudimo atsakymo papildomos naudingosios apkrovos dydis baitais
- `CaptchaLayer(cap, path?)`: įgyvendina `@srv.Layer`, perima `POST <path>`, grąžina `icode` koduotą iššūkį ir nustato `Cache-Control: no-store`, taip pat žemesniems RPC sluoksniams įterpia patvirtinimo galinę dalį
- `Captcha()`: patvirtinimo pažymos tipas
- `extract_captcha(ctx)`: iš `ctx.captcha_answer()` iššifruoja paspaudimo atsakymą ir jį patvirtina (tos pačios partijos metu patvirtinama tik vieną kartą); duomenims trūkstant arba patvirtinimui nepavykus, sugeneruojamas naujas iššūkis ir išmetamas `Status(Captcha, ...)` su koduota naudingąja apkrova

### Linijinio protokolo ir kodavimo pagalbinės priemonės

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: fiksuoto 16 baitų dydžio patvirtinimo sėklos apvalkalas
- `WireKind` / `WireRound` / `WireChallenge`: su frontendo `Captcha.hix` suderinta iššūkio linijinio protokolo struktūra, palaikanti `icode_encode()` ir `icode_decode(bytes, limit?)`
- `ClickAnswer`: frontendo siunčomo atsakymo struktūra, apimanti `seed` ir `clicks` koordinatės masyvą
- `encode_challenge(ch)`: konvertuoja `@captcha.Challenge` į `WireChallenge` ir koduoja jį baitais
- `decode_click_answer(bytes)`: iššifruoja kliento atsakymą ir grąžina `(seed, Array[@captcha.Click])`
