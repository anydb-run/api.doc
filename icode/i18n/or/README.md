# anydb/icode

Native（LLVM）ଓ Wasm-GC—ଦୁଇଟି ଲକ୍ଷ୍ୟକୁ ନେଇ MoonBit କଲମ୍-ଆଧାରିତ ବାଇନାରୀ ସିରିଆଲାଇଜେସନ୍ ଓ ଡିସିରିଆଲାଇଜେସନ୍ ଲାଇବ୍ରେରି, Rust ସଂସ୍କରଣ `icode` ଓ JS ସଂସ୍କରଣ `@i18n.site/icode` ସହିତ ଲିଟିଲ୍-ଏଣ୍ଡିଆନ୍ ଲାଇନ୍ ପ୍ରୋଟୋକଲ୍ରେ ବାଇଟ୍-ଦର-ବାଇଟ୍ ଅନ୍ୟସଙ୍ଗତି ବଜାୟ ରଖିଥାଏ।

ସମାନ ପ୍ରକାରର ଫିଲ୍ଡଗୁଡ଼ିକୁ କଲମ୍ ଅନୁଯାୟୀ ପୁନଃସଂଗଠିତ କରାଯାଏ, ବିଟ୍ କମ୍ପ୍ରେସନ୍, PFOR ଆଉଟଲାଇଅର୍ ରିପଏର, ଷ୍ଟ୍ରିଙ୍ଗ୍ ସେଗମେଣ୍ଟେଡ୍ ଡିକ୍ସନାରୀ ଓ v128 SIMD / ସ୍କେଲାର ଚ୍ୟାନେଲ୍ ମିଶ୍ରିତ ଭାବେ ଉଚ୍ଚ ଥ୍ରୁପୁଟ୍ ଓ କମ୍ ଏନକୋଡିଂ ଆକାର—ଦୁହେଁକୁ ସନ୍ତୁଳିତ କରି ରଖିଥାଏ।

## ଇନଷ୍ଟଲେସନ୍ ଓ କନଫିଗୁରେସନ୍

ପ୍ରୋଜେକ୍ଟରେ ରନ୍‌ଟାଇମ୍ ଡିପେଣ୍ଡେନ୍ସୀ ଯୋଡ଼ି କୋଡ୍ ଜେନେରେସନ୍ କମାଣ୍ଡ-ଲାଇନ୍ ଟୁଲ୍‌ଟି ଇନଷ୍ଟଲ୍ କରନ୍ତୁ:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

ଯେଉଁ ପ୍ୟାକେଜ୍ ଡିରେକ୍ଟୋରିରେ ଏନ୍କୋଡିଂ ଓ ଡିକୋଡିଂ ଆବଶ୍ୟକ, ସେଠାରେ `moon.pkg` କନଫିଗର କରନ୍ତୁ (MoonBit ବାହ୍ୟ ଟୁଲ୍ ଆଟ୍ରିବ୍ୟୁଟ୍ ନେମ୍ସ୍ପେସ୍ `#icode.*` ବ୍ୟବହାର କରି, କମ୍ପାଇଲର୍‌ରେ ଶୂନ ଚେତାବନୀ, କୌଣସି ଚେତାବନୀ ଦବା କରିବାକୁ ପଡ଼ିବ ନାହିଁ):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## ଶୀଘ୍ର ଆରମ୍ଭ

ଷ୍ଟ୍ରକ୍ଚର୍ କିମ୍ବା ଏନ୍ୟୁମେରେସନ୍‌ରେ `#icode._` ଆନୋଟେଟ୍ କରନ୍ତୁ (କିମ୍ବା ପୃଥକ ଭାବେ `#icode.encode` / `#icode.decode` ଆନୋଟେଟ୍ କରନ୍ତୁ):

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

`icode-gen` ଚାଳିତ କରି ସମାନ ଡିରେକ୍ଟୋରୀରେ `*.icode.mbt` ଏନକୋଡିଂ-ଡିକୋଡିଂ କୋଡ୍ ଜେନରେଟ୍ କରନ୍ତୁ (CI ଯାଞ୍ଚ ମୋଡ୍‌ରେ `icode-gen --check` ବ୍ୟବହାର କରାଯାଏ):

```bash
icode-gen
icode-gen --check
```

ବ୍ୟାପାରୀ କୋଡ୍‌ରେ ସିଧାସଳଖ ସିରିଆଲାଇଜ୍ କିମ୍ବା ଡିସିରିଆଲାଇଜ୍ କରନ୍ତୁ:

```moonbit
// ସିଧାସଳଖ ଏନକୋଡିଂ ଓ ଡିକୋଡିଂ
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// ଆଉଟପୁଟ୍ ବାଫର ପୁନର୍ବ୍ୟବହାର କରି ମେମୋରୀ ଆଲୋକେସନ୍ ହ୍ରାସ କରନ୍ତୁ
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// କଷ୍ଟମ ଡିକୋଡିଂ ଦୈର୍ଘ୍ୟ ସୀମା (ଦୁର୍ଭାବ ସମ୍ବେଧନାକୃତ ବିକୃତ ଇନପୁଟରୁ ସୁରକ୍ଷା ପାଇଁ)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## ମଡ୍ୟୁଲ୍ ଗଠନ

- `anydb/icode/lib`: ମୂଳଭୂତ କଲମ୍-ଆଧାରିତ ବାଇନରୀ ରନଟାଇମ୍ (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD ଓ ସ୍କାଲାର କମ୍ପ୍ରେସନ୍ ଡିକୋଡର୍)
- `anydb/icode/ast`: `moonbitlang/parser` ଉପରେ ଆଧାରିତ `#icode.*` ସିଣ୍ଟାକ୍ସ ପାର୍ସିଂ ଓ କୋଡ୍ ଜେନେରେଟର୍ ଲାଇବ୍ରେରି
- `anydb/icode/icode-gen`: ସ୍ୱାଧୀନ ଏକ୍ସିକ୍ୟୁଟେବଲ୍ କୋଡ୍ ଜେନରେଟିଂ ଟୁଲ୍ `icode-gen`, ଯାହା ସୋର୍ସ କୋଡ୍ ସ୍କାନ୍ କରି `*.icode.mbt` ଜେନରେଟ୍ କରେ

## ପ୍ରଦର୍ଶନ ମୂଲ୍ୟାଙ୍କନ

`log`, `mesh`, `minecraft_savedata`, `mk48` ଚାରୁଟି ବେଞ୍ଚମାର୍କ୍ ଆଧାରରେ, Native (Apple M2 Max) ଓ Wasm-GC (moonrun release) ରେ ଅଫିସିଆଲ୍ `moonbitlang/protobuf` ଓ `@json` ସହ ତୁଳନା:

- `moonbitlang/protobuf` ସହ ତୁଳନାରେ: ଡୁଆଲ୍-ଟାର୍ଗେଟ୍ ସିରିଆଲାଇଜେସନ୍‌ର ଜ୍ୟାମିତିକ ହାରାହାରି ଥ୍ରୁପୁଟ୍ 16.5x ବୃଦ୍ଧି (Native 31.0x, Wasm-GC 8.8x), ଡିସିରିଆଲାଇଜେସନ୍ 10.8x ବୃଦ୍ଧି (Native 8.9x, Wasm-GC 13.0x), ମୂଳ ଆକାର 57.5% ହ୍ରାସ
- `core/json` ସହ ତୁଳନାରେ: ଡୁଆଲ୍-ଟାର୍ଗେଟ୍ ସିରିଆଲାଇଜେସନ୍‌ର ଜ୍ୟାମିତିକ ହାରାହାରି ଥ୍ରୁପୁଟ୍ 23.6x ବୃଦ୍ଧି (Native 33.1x, Wasm-GC 16.8x), ଡିସିରିଆଲାଇଜେସନ୍ 28.8x ବୃଦ୍ଧି (Native 26.7x, Wasm-GC 31.1x), ମୂଳ ଆକାର 87.6% ହ୍ରାସ

![MoonBit ସିରିଆଲାଇଜେସନ୍ ଓ ଡିସିରିଆଲାଇଜେସନ୍ ଥ୍ରୁପୁଟ୍ ତୁଳନା (Native ଓ Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit ଏନକୋଡିଂ ଆକାର ତୁଳନା (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
