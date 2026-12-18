# hix/captcha

`hix` RPC සේවාදායකය සඳහා වූ තෝරාගැනීමේ සත්‍යාපන කේත මැදිස්ථානිකය සහ රේඛීය ප්‍රොටෝකෝල ඇසුරුම.

HTTP මාර්ග මැදිස්ථානිකය සවි කළ පසු `POST /captcha` අභියෝගය යැවීම ස්වයංක්‍රීයව සකසයි; RPC ක්‍රියාත්මක ශ්‍රිතය `extract_captcha` කැඳවන විට, සමූහ ඉල්ලීම් විස්තාරණ පාර්ශ්වයෙන් පරිශීලකයාගේ ක්ලික් ඛණ්ඩාංක විසංකේතනය කර, යටිතල සත්‍යාපනය කැඳවයි; අසාර්ථක වීමක් හෝ දත්ත නොමැති වීමක් සිදු වූ විට නව අභියෝගයක් සහ `Captcha` තත්ත්ව ෆ්‍රේමයක් ස්වයංක්‍රීයව යවයි.

යටිතල අංශු සත්‍යාපන කේත එන්ජිනය සඳහා [captcha](https://github.com/anydb-run/api/tree/main/captcha) බලන්න; Valkey/Redis මත පදනම් වූ තත්ත්වරහිත බීජ ගබඩාව සඳහා [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) බලන්න.

## භාවිත උදාහරණය

`moon.pkg` තුළ ආයාත් කරන්න:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

සත්‍යාපන කේත මැදිස්ථානිකය සවි කර, ආරක්ෂිත RPC අන්තයකින් සත්‍යාපනය විස්තර කරන්න:

```moonbit
// යටිතල සත්‍යාපන කේත උදාහරණයක් ආරම්භ කර මැදිස්ථානිකය සවි කරන්න (පෙරනිමියෙන් POST /captcha අනුවරණය කරයි)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// මනුෂ්‍ය-යන්ත්‍ර සත්‍යාපනය අවශ්‍ය RPC අතුරුමුහුණත් තුළ විස්තරකයා කැඳවන්න
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## අතුරුමුහුණත් විස්තර

### මැදිස්ථානිකය සහ විස්තරකයා

- `DEFAULT_CAPTCHA_PATH`: පෙරනිමි අභියෝග නිර්මාණ මාර්ග පථය `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: ක්ලික් පිළිතුරු විස්තාරණ පාර්ශ්වයට උපරිමව ඉඩ දෙන බයිට් සංඛ්‍යාව
- `CaptchaLayer(cap, path?)`: `@srv.Layer` ක්‍රියාත්මක කරයි; `POST <path>` අවහිර කර `icode` කේතිත අභියෝගයක් ආපසු දෙයි, `Cache-Control: no-store` සක්‍රිය කරයි, සහ පහළ RPC සඳහා සත්‍යාපන පසුබිම ඇතුළත් කරයි
- `Captcha()`: සත්‍යාපන කේත සාර්ථක ලකුණු වර්ගය
- `extract_captcha(ctx)`: `ctx.captcha_answer()` තුළින් ක්ලික් පිළිතුරු විසංකේතනය කර සත්‍යාපනය කරයි (එකම කාණ්ඩයක් තුළ එක් වරක් පමණක් සත්‍යාපනය කරයි); දත්ත නොමැති වීමක් හෝ සත්‍යාපනය අසාර්ථක වීමක් සිදු වූ විට නව අභියෝගයක් නිර්මාණය කර, කේතිත පාර්ශ්වයක් සහිත `Status(Captcha, ...)` එකක් නිකුත් කරයි

### රේඛීය ප්‍රොටෝකෝල සහ කේතන සහාය

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: ස්ථිර දිග බයිට් 16ක සත්‍යාපන කේත බීජ ඇසුරුම් වර්ගය
- `WireKind` / `WireRound` / `WireChallenge`：ඉදිරිපස පැත්තේ `Captcha.hix` සමඟ පෙළගැස්වූ අභියෝග රේඛා ප්‍රොටෝකෝල ව්‍යුහයක්, `icode_encode()` සහ `icode_decode(bytes, limit?)` සඳහා සහාය සපයයි
- `ClickAnswer`：ඉදිරිපස පැත්තෙන් යවන ලද පිළිතුරු ව්‍යුහයක්, `seed` සහ `clicks` සැකසුම් අනුක්‍රමය ඇතුළත්
- `encode_challenge(ch)`：`@captcha.Challenge` ට `WireChallenge` බවට පරිවර්තනය කර බයිට් ලෙස කේතනය කරයි
- `decode_click_answer(bytes)`：පාරිභෝගික පිළිතුරු විකේතනය කර `(seed, Array[@captcha.Click])` ආපසු ලබා දෙයි
