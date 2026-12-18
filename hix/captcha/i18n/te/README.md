# hix/captcha

`hix` RPC సర్వర్‌కు లక్ష్యంగా ఉన్న క్లిక్-ఆధారిత క్యాప్చా మిడిల్‌వేర్ మరియు వైర్ ప్రోటోకాల్ ప్యాకేజింగ్.

HTTP రూటింగ్ మిడిల్‌వేర్‌ను మౌంట్ చేసిన తర్వాత `POST /captcha` ద్వారా ప్రశ్నలను స్వయంచాలకంగా పంపుతుంది; RPC ప్రాసెసింగ్ ఫంక్షన్ `extract_captcha`ను కాల్ చేసినప్పుడు బ్యాచ్ రిక్వెస్ట్ ఎక్స్‌టెన్షన్ పేలోడ్‌లోని వినియోగదారు క్లిక్ కోఆర్డినేట్‌లను డీకోడ్ చేసి, అడుగుస్థాయి ధృవీకరణను కాల్ చేస్తుంది; విఫలమైతే లేదా డేటా లేకపోతే స్వయంచాలకంగా కొత్త ప్రశ్నను మరియు `Captcha` స్థితి ఫ్రేమ్‌ను పంపుతుంది.

అడుగుస్థాయి పార్టికల్ క్యాప్చా ఇంజిన్‌కు [captcha](https://github.com/anydb-run/api/tree/main/captcha) చూడండి; Valkey/Redis ఆధారిత స్టేట్‌లెస్ సీడ్ నిల్వకు [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) చూడండి.

## ఉపయోగ ఉదాహరణ

`moon.pkg`లో దిగుమతి చేసుకోండి:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

క్యాప్చా మిడిల్‌వేర్‌ను మౌంట్ చేసి, రక్షిత RPC ఎండ్‌పాయింట్‌లో ధృవీకరణను సంగ్రహించండి:

```moonbit
// అడుగుస్థాయి క్యాప్చా ఇన్‌స్టాన్స్‌ను ప్రారంభించి మిడిల్‌వేర్‌ను మౌంట్ చేయండి (డిఫాల్ట్‌గా POST /captchaను లిసెన్ చేస్తుంది)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// మానవ-యంత్ర ధృవీకరణ అవసరమైన RPC ఇంటర్‌ఫేస్‌లో ఎక్స్‌ట్రాక్టర్‌ను కాల్ చేయండి
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## ఇంటర్‌ఫేస్ వివరణ

### మిడిల్‌వేర్ మరియు ఎక్స్‌ట్రాక్టర్

- `DEFAULT_CAPTCHA_PATH`: డిఫాల్ట్ ఛాలెంజ్ సృష్టి రూట్ పాత్ `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: క్లిక్ సమాధాన ఎక్స్‌టెన్షన్ పేలోడ్‌కు అనుమతించబడిన గరిష్ఠ బైట్‌ల సంఖ్య
- `CaptchaLayer(cap, path?)`: `@srv.Layer`ను అమలు చేస్తుంది; `POST <path>`ను ఇంటర్‌సెప్ట్ చేసి `icode` ఎన్‌కోడ్ చేసిన ఛాలెంజ్‌ను తిరిగి ఇస్తుంది, అలాగే `Cache-Control: no-store`ను సెట్ చేస్తుంది; దిగువ RPCకు ధృవీకరణ బ్యాకెండ్‌ను ఇన్‌జెక్ట్ చేస్తుంది
- `Captcha()`: క్యాప్చా పాస్ మార్కర్ టైప్
- `extract_captcha(ctx)`: `ctx.captcha_answer()` నుండి క్లిక్ సమాధానాన్ని డీకోడ్ చేసి ధృవీకరిస్తుంది (అదే బ్యాచ్‌లో ఒక్కసారి మాత్రమే ధృవీకరిస్తుంది); సమాధానం లేకపోతే లేదా ధృవీకరణ విఫలమైతే కొత్త ఛాలెంజ్‌ను సృష్టించి, ఎన్‌కోడ్ చేసిన పేలోడ్‌తో `Status(Captcha, ...)`ను ప్రసారం చేస్తుంది

### వైర్ ప్రోటోకాల్ మరియు ఎన్‌కోడింగ్ సహాయకాలు

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: స్థిర-పొడవు 16 బైట్‌ల క్యాప్చా సీడ్ ప్యాకేజింగ్ టైప్
- `WireKind` / `WireRound` / `WireChallenge`: ఫ్రంట్‌ఎండ్ `Captcha.hix`తో అనురూపమైన ఛాలెంజ్ వైర్ ప్రోటోకాల్ స్ట్రక్చర్‌లు; `icode_encode()` మరియు `icode_decode(bytes, limit?)`లను మద్దతు ఇస్తాయి
- `ClickAnswer`: ఫ్రంట్‌ఎండ్ సమర్పించే సమాధాన స్ట్రక్చర్; `seed` మరియు `clicks` కోఆర్డినేట్ అరేను కలిగి ఉంటుంది
- `encode_challenge(ch)`: `@captcha.Challenge`ను `WireChallenge`గా మార్చి బైట్‌లుగా ఎన్‌కోడ్ చేస్తుంది
- `decode_click_answer(bytes)`: క్లయింట్ సమాధానాన్ని డీకోడ్ చేసి `(seed, Array[@captcha.Click])`గా తిరిగి ఇస్తుంది
