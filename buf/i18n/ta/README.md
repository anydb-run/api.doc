# buf

பூஜ்ஜிய-நகல் விரிவாக்கக்கூடிய பைட் பிஃபர், நகர்வு ஸ்ட்ரீம் படிப்பு பிஃபர், எந்த-முனை முழு எண் படி-எழுத நூலகம்; Native, Wasm-GC, Wasm மற்றும் JS இலக்குகளை ஒரே நேரத்தில் ஆதரிக்கிறது.

`FixedArray[Byte]` அடிப்படை தொடர் சேமிப்பாக அமைந்தது; எழுதும் பக்கத்தில் `ByteBuf` உள்ளமைந்த முழு எண் எழுதுதல் மற்றும் இடத்தில் பின்செயலாக்கத்தை வழங்குகிறது; படிக்கும் பக்கத்தில் `ReadBuf` சராசரி நேரியல் நேர நகர்வு ஜன்னல் மற்றும் பூஜ்ஜிய-நகல் முழு எண், ASCII, UTF-8, வரி வரையீடு தேடலை வழங்குகிறது; வெகுநேரம் முழுவதும் குறைத்து நினைவகத்தை திருப்புகிறது.

## பயன்பாட்டு எடுத்துக்காட்டு

`moon.pkg`-இல் இவ்வாறு இணைக்கவும்:

```moonbit
import {
  "anydb/api/buf",
}
```

`ByteBuf`-ஐப் பயன்படுத்தி இருபதிவுச் செய்தியை அமைத்து நீளத்தை மீள்நிரப்பவும்; `ReadBuf`-ஐப் பயன்படுத்தி தரவுத் தொகுதிகளை ஸ்ட்ரீம் முறையில் பகுப்பாய்வு செய்யவும்:

```moonbit
// திறன் குறிப்பின்படி எழுத்து பிஃபரை உருவாக்கு; அடையாளம், இடப்பிடிப்பு நீளம், சுமை ஆகியவற்றை வரிசைப்படி எழுது
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// நகர்வு படிப்பு பிஃபரை பயன்படுத்தி புலங்கள் மற்றும் வரி வரையீடுகளை படிப்படியாக படி
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## இடைமுக விளக்கம்

### எழுத்து பிஃபர்

- `ByteBuf(capacity?)`: விருப்பத்திற்குரிய தொடக்க திறனுடன் எழுத்து பிஃபரை உருவாக்கு
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: எழுதப்பட்ட பைட் எண்ணிக்கை, அடிப்படை திறன், `FixedArray[Byte]` ஆகியவற்றை கேட்கவும்
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: பிஃபரை மீண்டும் பயன்படுத்து, நீளத்தை சரிசெய் அல்லது வெகுநேரத்தில் சுருக்கு
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: ஒற்றை பைட், நிலையான நீள அரே துண்டு, `BytesView`, UTF-8 உரை, பூஜ்ஜிய ஒதுக்கல் பன்னிரும முழு எண்களை சேர்
- `utf8_byte_length(text)`: `write_string_utf8` பைட்டுகளுடன் பொருந்தும் UTF-8 நீளத்தை பூஜ்ஜிய ஒதுக்கலாக கணக்கிடு
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: குறுக்கு முனை முழு எண்களை சேர்ப்பு மற்றும் இடத்தில் பின்செயலாக்கம்
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: பெரிய முனை முழு எண்களை சேர்ப்பு மற்றும் இடத்தில் பின்செயலாக்கம்
- `view()` / `to_bytes()`: எழுதப்பட்ட பகுதியின் பூஜ்ஜிய-நகல் `BytesView` திருப்பவும் அல்லது மாறாத `Bytes` ஏற்றுமதி செய்யவும்

### நகர்வு படிப்பு பிஃபர்

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: நிரந்தர திறன் மற்றும் வெகுநேர மீட்டெடுத்தல் வரம்புடன் ஸ்ட்ரீம் படிப்பு பிஃபரை உருவாக்கு
- `push(chunk)` / `consume(n)` / `clear()`: துண்டுகளை சேர், நுகர்வு ஜன்னலை முன்னகரையு; வரம்பை தாண்டிய நுகர்வு பூஜ்ஜியமாகும் போது நிரந்தர திறனுக்கு சுருக்கு
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: படிக்காத ஜன்னலை கேட்கவும், இறையீட்டு படிப்பு, பூஜ்ஜிய-நகல் பார்வை துண்டிப்பு, பைட் பிரித்தெடுப்பு ஆகியவற்றை ஆதரிக்கவும்
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: நகல் இல்லா பெரிய முனை மற்றும் குறுக்கு முனை முழு எண் படிப்பு
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: SWAR அடிப்படையிலான பூஜ்ஜிய ஒதுக்கல் குறியிடப்பட்ட பன்னிரும ASCII முழு எண் பகுப்பாய்வு மற்றும் மேல்தாக்க சரிபார்ப்பு
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: பூஜ்ஜிய-நகல் ASCII சரிபார்ப்பு, மேல்-கீழ் எழுத்து வேறுபாடு புறக்கணிக்கும் ஒப்பீடு, சரம் குறிபரிமாணம்
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: ஒற்றை பைட், CRLF, வெகுவரி பிரிப்பு இடங்களை தேடு

### நிலையான பிஃபர் மற்றும் உரை-பைட் மாற்ற கருவிகள்

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: `BytesView` குறிப்பிட்ட இடப்பெயர்வில் முழு எண்களை படி
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: `FixedArray[Byte]`-க்கு நேரடியான குறுக்கு முனை படி-எழுது
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Latin-1 பைட்டுகள் மற்றும் ஒற்றை-பைட் JS சரங்களுக்கு இடையேயான இரு-திசை மாற்றம்

## செயல் திறன் மதிப்பீடு

${ ./bench.md }

மதிப்பீட்டு மூல குறியீடு மற்றும் வரைபட ஸ்கிரிப்டுகளை [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) இல் காண்க.
