# hix/bench

`hix` RPC ஃபிரேம்வொர்க்கின் மைக்ரோ-பெஞ்ச்மார்க் மற்றும் எண்ட்-டு-எண்ட் ஷெட்யூலிங் செயல்திறன் சோதனைத் தொகுப்பு; இது லைன் புரோட்டோகால் என்கோடிங்/டிகோடிங், Cookie என்கோடிங் மற்றும் சர்வர் பக்க நிகழ்த்தப்படும் கோரிக்கைகளின் விநியோகத்தை உள்ளடக்குகிறது. மேலும், Rust-இன் அசல் `hix` குறிப்பு செயலாக்கத்துடன் ஒப்பிடப்படுகிறது.

முக்கிய கூறுகளை [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) மற்றும் [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) ஆகியவற்றில் பார்க்கவும்.

## இயக்கும் முறை

Native அல்லது Wasm-GC கீழ் release பெஞ்ச்மார்க்கை இயக்கவும்:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Native, Wasm-GC மற்றும் Rust குறிப்புக் குழு ஆகிய அனைத்து பெஞ்ச்மார்க்குகளையும் இயக்கி, சுருக்கத்தை வெளியிடவும்:

```bash
bun ./hix/bench/script/run.js
```

## மதிப்பீட்டுப் பிரிவுகள்

- `frame_encode_16` / `frame_encode_into_16`: தொகுதி பதில் ஃபிரேம்களைத் தனித்தனியாக என்கோட் செய்தல் மற்றும் பஃபரை மறுபயன்படுத்தி என்கோட் செய்தல்
- `frame_decode_16` / `frame_decode_view_16`: தொகுதி பதில் ஃபிரேம்களை முழுமையாக டிகோட் செய்தல் மற்றும் zero-copy பார்வையைப் பயன்படுத்தி சுற்றிப் பார்த்தல்
- `call_li_roundtrip_8`: `CallLi` தொகுதி கோரிக்கைகளின் `icode` என்கோடிங்/டிகோடிங் மற்றும் அளவுருச் சரிபார்ப்பு சுற்றுப்பயணம்
- `b64url_roundtrip_64`: சாதன Cookie-வின் base64url என்கோடிங்/டிகோடிங் திறன்
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: ஒற்றை ஒருதலை RPC அழைப்பு, ஒரே நேரத்தில் தொகுதி அழைப்புகள் மற்றும் சர்வர் பக்க ஸ்ட்ரீம் புஷ் ஆகியவற்றின் எண்ட்-டு-எண்ட் ஷெட்யூலிங்
- `cookie_i_existing`: `CookieI` மிடில்வேரை இணைத்து, செல்லுபடியாகும் சாதன Cookie-வுடன் முழு RPC இணைப்பு நேரத்தை அளவிடுதல்
