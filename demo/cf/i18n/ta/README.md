# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core) அடிப்படையில் Cloudflare Workers Wasm-GC-இல் பைனரி RPC மற்றும் சரிபார்ப்புக் குறியீட்டு இடைமுகங்களை இயக்கும் பின்னணி எடுத்துக்காட்டு; `cloudflare:sockets` மூலம் PostgreSQL மற்றும் Valkey நோட்களைக் கண்டறிகிறது (நிலையான கோப்புகளை விளக்கவில்லை).

இயங்குகிற கோரிக்கைகள் JSPI அல்லாத கால்பேக் பாலம் வழியாக MoonBit கொரூட் நூல்களுக்குள் நுழைகின்றன, அசல் நுழைவாயிலுடன் ஒத்த வணிக வழித்தடத் தேர்வு மற்றும் பல-நோட் தோல்வி மாற்றத்தை நிறைவேற்றுகின்றன.

முன்புற ஒருங்கிணைப்புச் சோதனைக்கு (எ.கா. `Captcha.hix`), `~/rs/any/webc`-இல் `bun dev`-ஐ இயக்கி, இயல்புநிலையில் `18762` துறைமகத்தைக் கண்காணிக்கும் `bun demo/cf/dev.js`-உடன் பயன்படுத்தவும்.

## கட்டமைப்பு மற்றும் மறுபயன்பாடு

- இலக்கு-குறுக்கு கண்டறிதல் பொருத்து நூலகம் [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): `PG_URL` மற்றும் `VK_URL` பகுப்பாய்வு மற்றும் பல-நோட் கண்டறிதல் தர்க்கத்தை மூடும்; இந்த எடுத்துக்காட்டு மற்றும் [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) ஆகிய இரண்டால் பகிர்ந்து பயன்படுத்தப்படுகிறது
- நுழைவாயில் பிணைப்பு [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): மாட்யூல் தொடக்கத்தில் `@cf_sock.init_cf_sockets()`, `@demo_db.register()` மற்றும் வழித்தடத் தொழிற்சாலையைப் பதிவுசெய்து, தாய் அமைப்புக்கு `cf_on` மற்றும் `http_start` ஆகியவற்றை ஏற்றுமதி செய்கிறது
- சாக்கெட் பாலம் நுழைவாயில் [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): தூய HTTP பாலத்தின் அடிப்படையில் `cloudflare:sockets`-ஐ இணைத்து, [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) மூலம் கோரிக்கைகளை நேரடியாகப் பால அடுக்குக்கு மறுதிசைக்கிறது
- பொது ஸ்கிரிப்ட்கள் மற்றும் சோதனை உதவிகள்: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) இருபது ஃபிரேம் குறியாக்கம்/பிரிப்பாய்வையும் செயல்பாட்டு அடையாளப் பகுப்பாய்வும் கையாள்கிறது, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) `workerd` இயக்கக் கோப்புறையை ஒருங்கிணைக்கிறது, [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) உள்ளூர் உருவகப்படுத்தப்பட்ட சேவையை வழங்குகிறது

## செயல்திறன் மற்றும் அளவு மேம்பாடு

- உள்ளே SIMD128 உத்திகள்: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) `wasm` மற்றும் `wasm-gc` இலக்குகளுக்கு [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm)-ஐ இயக்குகிறது, `@simd` வெகுதி உத்திகளைப் பயன்படுத்தி பஃபர் பைட்டுத் தேடலை விரைவுபடுத்துகிறது
- ஒருங்கிணைந்த மேம்பாட்டு முன்அமைப்புகள்: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) மற்றும் [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) Cloudflare Workers ஆதரிக்கும் அம்சத் தொகுப்பைப் பராமரிக்கின்றன; [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) மற்றும் [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) இல் இயல்பாக இயக்கப்படுகின்றன
- வெளியீட்டு வெட்டுதல் மற்றும் பிழைபார்த்தல் சமநிலை: Release கட்டமைப்புகள் `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` மற்றும் `--strip-*` ஆகியவற்றை இயக்கி பிழைபார்த்தல் பிரிவுகளை நீக்குகின்றன; Debug கட்டமைப்புகள் `-O1 -g` மூலம் பிழைபார்த்தல் சின்னங்களைப் பாதுகாக்கின்றன; ஸ்கிரிப்ட் `--opt` மூலம் மேம்பாட்டு நிலையை மாற்ற அனுமதிக்கிறது
- இணைப்பு நேர வரிசை மேம்பாடு: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) `use-js-builtin-string` மற்றும் `imported-string-constants` ஆகியவற்றை இயக்கி, `wasm_esm_integration_builtins` உடன் சேர்ந்து வரிசைப் பாலம் அளவைக் குறைக்கிறது

## அமைப்பு விளக்கம்

- இலக்கு Worker பெயர்: உள்ளூர் `demo/cf/conf/cf/CF.js`-இல் `CF_NAME`-ஐ ஏற்றுமதி செய்யவும் அல்லது சூழல் மாறி `CF_WORKER_NAME` மூலம் மீறுதல்; அமைக்கப்படாவிட்டால் [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) பக்கம் திரும்புகிறது
- இடைமுக அனுமதித் தகவல்கள்: `~/.config/token/cf.js`-இல் `CF_TOKEN` மற்றும் `CF_ID` ஆகியவற்றை ஏற்றுமதி செய்யவும்
- தரவுத்தளம் மற்றும் கேஷ் கண்டறிதல்: `demo/cf/conf/cf/env.js`-ல் அல்லது சூழல் மாறிகளில் `PG_URL`, `VK_URL` நிறைவு செய்யவும்; பல சமமான நோட்களை ஆங்கிலத் தூரிப்புள்ளிகளால் பிரிக்கவும். [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) இதை `secret_text` என அடையாளம் காண்பதுடன் பதிவேற்றுதல் இணைப்பை உருவாக்கும்

```sh
# பல நோட் இணைப்புத் தொடரின் எடுத்துக்காட்டு
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## இயக்கம் மற்றும் விநியோகம்

```sh
# demo/native மற்றும் demo/cf ஆகியவற்றைச் சேர்க்கும் முழு-வழிச் சோதனையை இயக்குதல் (SIMD128, RPC, சரிபார்ப்புக் குறியீடு மற்றும் தோல்வி மாற்றத்தைச் சரிபார்க்கும்)
bun test ./demo/test.js

# உள்ளூர் workerd மேம்பாட்டுச் சேவையைத் தொடங்குதல் (இயல்புநிலையில் http://127.0.0.1:18762-ஐக் கண்காணிக்கும்)
bun demo/cf/dev.js

# Debug மற்றும் Release மேம்பாட்டு நிலைகளில் தனித்தனியாக உற்பத்திகளைத் தொகுக்கவும்
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# தொகுத்து மேம்படுத்தி, Cloudflare Workers-க்கு பதிவேற்றி விநியோகித்து, ஆன்லைன் சரிபார்ப்பை இயக்கவும்
bun demo/cf/dist.js
```
