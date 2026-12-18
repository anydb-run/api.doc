# anydb/icode

Native (LLVM) మరియు Wasm-GC అనే రెండు లక్ష్యాలకు అనుకూలమైన MoonBit కాలమ్-ఆధారిత బైనరీ సీరియలైజేషన్ మరియు డీసీరియలైజేషన్ లైబ్రరీ; Rust వెర్షన్ `icode` మరియు JS వెర్షన్ `@i18n.site/icode`లతో లిటిల్-ఎండియన్ లైన్ ప్రోటోకాల్‌లో బైట్-బైట్ పరస్పర సమన్వయం కలిగి ఉంది.

సారూప్య ఫీల్డ్‌లను కాలమ్‌ల ప్రకారం పునర్వ్యవస్థీకరించి, బిట్ కంప్రెషన్, PFOR ఎక్స్‌షన్ పాచ్‌లు, స్ట్రింగ్ సెగ్మెంటెడ్ డిక్షనరీ మరియు v128 SIMD / స్కేలర్ చానెల్‌లను కలిపి, అధిక థ్రూపుట్ మరియు తక్కువ ఎన్‌కోడింగ్ పరిమాణం రెండింటినీ సమతుల్యం చేస్తుంది.

## ఇన్‌స్టాలేషన్ మరియు కాన్ఫిగరేషన్

ప్రాజెక్ట్‌లో రన్‌టైమ్ డిపెండెన్సీలను జోడించి, కోడ్ జనరేషన్ కమాండ్-లైన్ టూల్‌ను ఇన్‌స్టాల్ చేయండి:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

ఎన్‌కోడింగ్/డీకోడింగ్ అవసరమైన ప్యాకేజి డైరెక్టరీలో `moon.pkg`ను కాన్ఫిగర్ చేయండి (MoonBit బాహ్య టూల్ యాట్రిబ్యూట్ నేమ్‌స్పేస్ `#icode.*`ను ఉపయోగించండి; కంపైలర్‌లో జీరో వార్నింగ్‌లు, ఏ అలర్ట్‌లనూ నిలిపివేయాల్సిన అవసరం లేదు):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## త్వరిత ప్రారంభం

స్ట్రక్చర్ లేదా ఎన్యుమ్‌పై `#icode._`ను అనోటేట్ చేయండి (లేదా విడిగా `#icode.encode` / `#icode.decode`ను అనోటేట్ చేయండి):

```moonbit
#icode._
pub enum Kind {
  Sensor
  Gateway
}

#icode._
pub struct Metric {
  id : UInt
  kind : Kind
  label : String
  value : Float
}
```

`icode-gen`ను నడిపించి, అదే డైరెక్టరీలో `*.icode.mbt` ఎన్‌కోడింగ్-డీకోడింగ్ కోడ్‌ను జనరేట్ చేయండి (CI చెక్ మోడ్‌లో `icode-gen --check` ఉపయోగించండి):

```bash
icode-gen
icode-gen --check
```

బిజినెస్ కోడ్‌లో నేరుగా సీరియలైజ్ లేదా డీసీరియలైజ్ చేయండి:

```moonbit
// నేరుగా ఎన్‌కోడ్ మరియు డీకోడ్ చేయడం
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// మెమరీ అలొకేషన్‌లను తగ్గించడానికి అవుట్‌పుట్ బఫర్‌ను పునఃఉపయోగించడం
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// కస్టమ్ డీకోడింగ్ పొడవు పరిమితి (దురుద్దేశపూర్వక వికృత ఇన్‌పుట్‌ల నుండి రక్షణ)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## మాడ్యూల్ నిర్మాణం

- `anydb/icode/lib`: కోర్ కాలమ్-ఆధారిత బైనరీ రన్‌టైమ్ (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD మరియు స్కేలర్ కంప్రెషన్ డీకోడర్‌లు)
- `anydb/icode/ast`: `moonbitlang/parser`పై ఆధారపడిన `#icode.*` సింటాక్స్ పార్సింగ్ మరియు కోడ్ జనరేటర్ లైబ్రరీ
- `anydb/icode/icode-gen`: స్వతంత్ర ఎక్జ్యూటబుల్ కోడ్ జనరేషన్ టూల్ `icode-gen`; ఇది సోర్స్ కోడ్‌ను స్కాన్ చేసి `*.icode.mbt`లను జనరేట్ చేస్తుంది

## పనితీరు మూల్యాంకనం

`log`, `mesh`, `minecraft_savedata`, `mk48` అనే నాలుగు బెంచ్‌మార్క్ సమూహాల ఆధారంగా, Native (Apple M2 Max) మరియు Wasm-GC (moonrun release) పరిస్థితుల్లో అధికారిక `moonbitlang/protobuf` మరియు `@json`లతో పోలిక:

- `moonbitlang/protobuf`తో పోలిస్తే: డ్యూయల్-టార్గెట్ సీరియలైజేషన్‌లో జ్యామితీయ సగటు థ్రూపుట్ 16.5x పెరుగుదల (Native 31.0x, Wasm-GC 8.8x), డీసీరియలైజేషన్‌లో 10.8x పెరుగుదల (Native 8.9x, Wasm-GC 13.0x), మూల పరిమాణం 57.5% తగ్గుదల
- `core/json`తో పోలిస్తే: డ్యూయల్-టార్గెట్ సీరియలైజేషన్‌లో జ్యామితీయ సగటు థ్రూపుట్ 23.6x పెరుగుదల (Native 33.1x, Wasm-GC 16.8x), డీసీరియలైజేషన్‌లో 28.8x పెరుగుదల (Native 26.7x, Wasm-GC 31.1x), మూల పరిమాణం 87.6% తగ్గుదల

![MoonBit సీరియలైజేషన్ మరియు డీసీరియలైజేషన్ థ్రూపుట్ పోలిక (Native మరియు Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit ఎన్‌కోడింగ్ పరిమాణ పోలిక (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
