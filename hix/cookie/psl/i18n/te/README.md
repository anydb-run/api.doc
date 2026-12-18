# hix/cookie/psl

పబ్లిక్ సఫిక్స్ లిస్ట్ ఆధారంగా రిజిస్టరబ్ డొమెయిన్ రిజాల్యూషన్‌ను Cookie డొమెయిన్ పాలసీ విస్తరణ.

భిత్తర నియమాల క్రమకాండాలు ద్వారా బహు-స్థాయి పబ్లిక్ సఫిక్స్‌లను తొలగించి పోర్టు మరియు అవాంఛిత అక్షరాలను ధృవీకరిస్తూ, [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) నికర్షకు సబ్‌డొమెయిన్ల మధ్య స్వయంచాలక Cookie భాగస్వామ్యం కోసం `CookieDomain` పాలసీను అందిస్తుంది.

## వినియోగ ఉదాహరణ

`moon.pkg` లోకి తీసుకురావడం:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

వాంఛన యొక్క రిజిస్టరబ్ డొమెయిన్‌ను స్వయంచాలకంగా తీసుకుని డివైస్ Cookie ను భాగస్వామ్యం చేయడం:

```moonbit
// api.example.com.cn యొక్క Cookie Domain ని example.com.cn గా సెట్ చేస్తుంది
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// రిజిస్టరబ్ డొమెయిన్‌ను ప్రత్యేకంగా పరిష్కరించి ధృవీకరిస్తుంది
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## ఇంటర్‌ఫేస్ వివరణ

- `auto_tld()`: వాంఛన డొమెయిన్ ఆధారంగా డైనమిక్‌గా రిజిస్టరబ్ డొమెయిన్ eTLD+1 ని లెక్కించే `@cookie.CookieDomain` పాలసీను అందిస్తుంది; యూని-లాబెల్ డొమెయిన్, IP లేదా ముఖ్య పబ్లిక్ సఫిక్స్ ను కలవడం వల్ల Host-Only గా తిరుగుతుంది
- `fixed(domain)`: ఇన్‌పుట్ చెల్లుబాటు అయ్యే మరియు పబ్లిక్ సఫిక్స్‌కాని రిజిస్టరబ్ డొమెయిన్ అని ధృవీకరిస్తుంది; ఉతతించిన తర్వాత స్థిరమైన `@cookie.CookieDomain` ని నిర్మిస్తుంది, లేనప్పుడు `@cookie.CookieError::BadDomain` ని విసరగతిస్తుంది
- `registrable_domain(host)`: ప్రామాణీకరించిన హోస్ట్‌నామ్‌ను (పోర్టు తొలగించి, చివరి పుంక్తం తీసి, చిన్న అక్షరాలకు మార్చి) అనుసరించి eTLD+1 ని పరిష్కరిస్తుంది; ఇన్‌పుట్ IP, localhost, ముఖ్య పబ్లిక్ సఫిక్స్ లేదా అవాంఛిత వ్యాకరణం అయితే `None` ని తిరిగి ఇస్తుంది
