# buf/bench

உயர் செயல்திறன் கொண்ட பைட் பஃப்ரு மற்றும் பூஜ்ஜிய-காப்பி ஸ்கேனிங் அளவகற்றல் தொகுப்பு; [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` மற்றும் `ReadBuf`) ஐ நிலையான நூலகத்தின் `@buffer.Buffer`, `BytesView` மற்றும் ஸ்கேலர் பகுப்பாய்வு நடைமுறைகளுடன் ஒப்பிடுகிறது.

## இயக்கும் முறை

Native அல்லது Wasm-GC கீழ் release அளவகற்றலை இயக்கவும்:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

அளவகற்றல் ஸ்கிரிப்ட் மூலம் இயக்கி ஒப்பீட்டு வரைபடங்கள் அல்லது சூட்புள்ளி பகுப்பாய்வை வெளியிடவும்:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## மதிப்பீட்டுப் பிரிவுகள்

- `push_u32_le_4k` / `push_u64_le_4k`: குறை-முனை வரிசை 32-பிட் மற்றும் 64-பிட் அடையாளமற்ற முழு எண்களைத் தொகுதியாக எழுதுதல்
- `push_bytes_64k` / `push_utf8_4k`: பெரிய பைட் சிளைச் சேர்ப்பு மற்றும் ASCII/UTF-8 சரக்கு குறியாக்க எழுதுதல்
- `frame_mux_4k`: நீளம் பின்-நிரப்புதல் (`patch_uint32_le`) உடைய பல-கட்டி இருபதிவு பொருள் பலபட எழுதுதல்
- `find_byte_4k` / `find_crlf_4k`: `ReadBuf` மூலம் ஒற்றைப் பைட் (`\n`) மற்றும் வரிமாற்று குறி (`\r\n`) வேக ஸ்கேனிங்
- `parse_i64_64x18`: `ReadBuf::parse_ascii_int64` மூலம் ASCII பதின்ம முழு எண்களைத் தொகுதியாகப் பகுப்பாய்வு செய்தல்
