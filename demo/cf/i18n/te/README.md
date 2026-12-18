# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core) ఆధారంగా, Cloudflare Workers Wasm-GC వాతావరణంలో బైనరీ RPC మరియు కెప్‌చా ఇంటర్‌ఫేస్‌లను నడిపించే బ్యాక్‌ఎండ్ ఉదాహరణ; `cloudflare:sockets` ద్వారా PostgreSQL మరియు Valkey నోడ్‌లను డిటెక్ట్ చేస్తుంది (స్థిర ఫైల్స్‌ను హోస్ట్ చేయదు).

JSPI-హేతర కేలబ్యాక్ బ్రిడ్జ్ ద్వారా డైనమిక్ రిక్వెస్ట్‌లు MoonBit కోరూటిన్‌లలోకి ప్రవేశిస్తాయి, నేటివ్ ఎంట్రి పాయింట్‌తో సమానమైన బిజినెస్ రూటింగ్ మరియు బహు-నోడ్ ఫెయిలోవర్ స్వీచ్‌ను అందిస్తాయి.

ఫ్రంట్‌ఎండ్ ఇంటిగ్రేషన్ టెస్టింగ్ (ఉదా. `Captcha.hix`) కోసం, `~/rs/any/webc` లో `bun dev` ను నడిపించండి; డీఫాల్ట్‌గా `18762` పోర్టును లిస్టెన్ చేసే `bun demo/cf/dev.js` తో కలిసి వాడండి.

## ఆర్కిటెక్చర్ మరియు పునర్వినియోగం

- క్రాస్-టార్గెట్ ప్రోబ్ అడాప్టర్ లైబ్రరీ [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): `PG_URL` మరియు `VK_URL` పార్సింగ్‌ను, మల్టీ-నోడ్ ప్రోబింగ్ లాజిక్‌ను ఎన్‌క్లాప్సులేట్ చేసి, ఈ ఉదాహరణ మరియు [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) రెండింటికి సాధారణ కాల్‌గా అందిస్తుంది
- ఎంట్రీ గ్లూ [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): మాడ్యూల్ ప్రారంభంలో `@cf_sock.init_cf_sockets()`, `@demo_db.register()` మరియు రూట్ ఫ్యాక్టరీని నమోదు చేసి, హోస్ట్‌కు `cf_on` మరియు `http_start`‌లను ఎక్స్‌పోర్ట్ చేస్తుంది
- సాకెట్ బ్రిడ్జ్ ఎంట్రి పాయింట్ [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): ప్యూర్ HTTP బ్రిడ్జ్ పై `cloudflare:sockets` ను మౌంట్ చేస్తుంది, [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) రిక్వెస్ట్‌లను బ్రిడ్జ్ స్థరం వద్దకి నేరుగా ఫార్వార్డ్ చేస్తుంది
- పబ్లిక్ స్క్రిప్ట్‌లు మరియు టెస్ట్ సహాయకాలు: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) బైనరీ ఫ్రేమ్ ఎన్‌కోడింగ్/డీకోడింగ్, ఫంక్షన్ ఐడెంటిఫైర్ పార్సింగ్‌లను నిర్వహిస్తుంది; [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) `workerd` రన్ డైరెక్టరీని అసెంబుల్ చేస్తుంది; [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) లోకల్ సిమ్యులేటెడ్ సర్వీస్‌ను అందిస్తుంది

## పనితీరు మరియు పరిమాణ ఆప్టిమైజేషన్

- ఇన్‌లైన్ SIMD128 నిర్దేశాలు: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) `wasm` మరియు `wasm-gc` లక్ష్యాల కోసం [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm)ను ఎనేబుల్ చేసి, `@simd` వెక్టర్ నిర్దేశాల సహాయంతో బఫర్ బైట్ రీట్రీవల్‌ను వేగవంతం చేస్తుంది
- యూనిఫైడ్ ఆప్టిమైజేషన్ ప్రీసెట్‌లు: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) మరియు [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) Cloudflare Workers మద్దతు పొందే ఫీచర్ సెట్‌ను నిర్వహిస్తాయి; [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) మరియు [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) ద్వారా డిఫాల్ట్‌గా ఎనేబుల్ చేయబడతాయి
- రిలీజ్ కటింగ్ మరియు డీబగ్గింగ్ సమతుల్యత: Release బిల్డ్‌లో `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` మరియు `--strip-*` ఎనేబుల్ చేసి డీబగ్ సెగ్మెంట్‌లను తొలగిస్తుంది; Debug బిల్డ్‌లో `-O1 -g` ఉపయోగించి డీబగ్ సింబల్‌లను నిలుపుతుంది; స్క్రిప్ట్ `--opt` ద్వారా ఆప్టిమైజేషన్ స్థాయిని ఓవర్‌రైడ్ చేయడానికి మద్దతు ఇస్తుంది
- లింక్ సమయం స్ట్రింగ్ ఆప్టిమైజేషన్: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) `use-js-builtin-string` మరియు `imported-string-constants`లను ఆన్ చేసి, `wasm_esm_integration_builtins`తో కలిపి స్ట్రింగ్ బ్రిడ్జ్ పరిమాణాన్ని తగ్గిస్తుంది

## కాన్ఫిగరేషన్ వివరణలు

- లక్ష్య Worker పేరు: లోకల్‌లో `demo/cf/conf/cf/CF.js` ద్వారా `CF_NAME`ను ఎక్స్‌పోర్ట్ చేయండి; లేదా ఎన్విరాన్‌మెంట్ వేరియబుల్ `CF_WORKER_NAME` ద్వారా ఓవర్‌రైడ్ చేయండి. కాన్ఫిగర్ చేయకపోతే [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)కు వెనక్కి వెళ్లుతుంది
- ఇంటర్‌ఫేస్ క్రెడెన్షియల్స్: `~/.config/token/cf.js`లో `CF_TOKEN` మరియు `CF_ID`లను ఎక్స్‌పోర్ట్ చేయండి
- డేటాబేస్ మరియు క్యాష్ గుర్తింపు: `demo/cf/conf/cf/env.js` లేదా పరిస్థితి చరరాశులలో `PG_URL`, `VK_URL` సెట్ చేయండి; అనేక సమాన నోడ్‌లను ఆంగ్ల కమా వేరు చేయాలి, [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) వీటిని `secret_text` గా గుర్తించి అప్‌లోడ్ చేసి బైండ్ చేస్తుంది

```sh
# అనేక నోడ్‌ల కనెక్షన్ స్ట్రింగ్ ఉదాహరణ
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## నిర్వహణ మరియు డిప్లాయ్‌మెంట్

```sh
# demo/native మరియు demo/cf ని కవర్ చేసే ఎండ్-టు-ఎండ్ టెస్ట్‌లను నడపండి (SIMD128, RPC, కెప్‌చా మరియు ఫెయిలోవర్ ధృవీకరణ)
bun test ./demo/test.js

# లోకల్ workerd డెవ్ సర్వీస్‌ను స్టార్ట్ చేయండి (డిఫాల్ట్: http://127.0.0.1:18762 పోర్టును లిస్టెన్ చేస్తుంది)
bun demo/cf/dev.js

# Debug మరియు Release ఆప్టిమైజేషన్ స్థాయిలతో విడివిడిగా బిల్డ్‌లను కంపైల్ చేయండి
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# ప్యాకేజ్ చేసి ఆప్టిమైజ్ చేసి, Cloudflare Workers కు అప్‌లోడ్ చేసి డిప్లాయ్ చేసి ఆన్‌లైన్ ధృవీకరణను నిర్వహించండి
bun demo/cf/dist.js
```
