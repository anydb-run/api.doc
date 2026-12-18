# buf

زیرو کاپی قابلِ توسیع بایٹ بفر، سلایڈنگ اسٹریمنگ ریڈ بفر اور بِگ اینڈین/لیٹل اینڈین صحیح اعداد کے پڑھنے لکھنے کی لائبریری، جو Native، Wasm-GC، Wasm اور JS اہداف کو سپورٹ کرتی ہے۔

`FixedArray[Byte]` کو زیرِمرحلہ مسلسل اسٹوریج کے طور پر استعمال کیا جاتا ہے؛ لکھنے والی جانب کا `ByteBuf` ان لائن صحیح عدد درج کرنا اور اسی مقام پر واپسی سے بھرنے کی سہولت فراہم کرتا ہے، جبکہ پڑھنے والی جانب کا `ReadBuf` اوسطاً خطی وقت میں سلایڈنگ ونڈو اور زیرو کاپی صحیح اعداد، ASCII، UTF-8 اور لائن ڈیلی میٹر تلاش کرنے کی س

## استعمال کا نمونہ

`moon.pkg` میں شامل کریں:

```moonbit
import {
  "anydb/api/buf",
}
```

`ByteBuf` سے بائنری پیغام تیار کریں اور لمبائی کو اصل مقام پر لکھیں، `ReadBuf` سے ڈیٹا پیکیٹ کو اسٹریم کے طور پر پارس کریں:

```moonbit
// گنجائش کی نشاندہی کے مطابق رائیٹ بفر بنائیں، ترتیب سے شناخت، پلیس ہولڈر لمبائی اور لوڈ لکھیں
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// سلڈنگ ریڈ بفر سے فیلڈز اور لائن ڈیلی میٹر کو متدرج طور پر پڑھیں
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## انٹرفیس کی تفصیل

### رائیٹ بفر

- `ByteBuf(capacity?)`: اختیاری ابتدائی گنجائش کے مطابق رائیٹ بفر بنائیں
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: لکھے گئے بائٹس کی تعداد، بنیادی گنجائش اور `FixedArray[Byte]` معلوم کریں
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: بفر کو دوبارہ استعمال کریں، لمبائی ایڈجسٹ کریں یا غیر فعال حالت میں گنجائش کم کریں
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: ایک بائٹ، متنصیف طول والا ایرے جزو، `BytesView`، UTF-8 متن اور بغیر الاٹ دس رقمی عدد شامل کریں
- `utf8_byte_length(text)`: بغیر الاٹ `write_string_utf8` کے بائٹس کے مطابق UTF-8 لمبائی کا حساب لگائیں
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: لِٹل اینڈ صحیح اعداد شامل کریں اور اصل مقام پر واپس لکھیں
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: بِگ اینڈ صحیح اعداد شامل کریں اور اصل مقام پر واپس لکھیں
- `view()` / `to_bytes()`: لکھے گئے حصے کا بغیر کاپی `BytesView` واپس کریں یا غیر بدلنے والا `Bytes` برآمد کریں

### سلڈنگ ریڈ بفر

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: مستقل گنجائش اور غیر فعال بازیافت کی حد کے ساتھ اسٹریم ریڈ بفر بنائیں
- `push(chunk)` / `consume(n)` / `clear()`: نئے چنک شامل کریں، کھپت کی ونڈو آگے بڑھائیں، اور حد سے زائد ہونے کے بعد کھپت صفر ہونے پر بفر کو مستقل گنجائش تک کم کریں
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: غیر پڑھی گئی ونڈو معلوم کریں، انڈیکس سے پڑھنے کی سہولت دیں، بغیر کاپی ویو اسلائس اور بائٹس نکالیں
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: بغیر کاپی بِگ اینڈ اور لِٹل اینڈ صحیح اعداد پڑھیں
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: SWAR پر
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`：زیرو کاپی ASCII جانچ، بے تفریقِ حروفِ اعظم و صغیر موازنہ اور اسٹرنگ ڈیکوڈنگ
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`：سنگل بائٹ، CRLF اور خالی سطر کے تقسیم مقامات کی تلاش

### مستقل بفر اور متن کے بائٹس میں تبدیلی اوزار

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`：`BytesView` میں مقررہ آف سیٹ پر انٹیجرز پڑھنا
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`：`FixedArray[Byte]` کے لیے لٹل اینڈیان براہِ راست پڑھنا اور لکھنا
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`：Latin-1 بائٹس اور سنگل بائٹ JS اسٹرنگس کے درمیان دو طرفہ تبدیلی

## کارکردگی کے جائزے

${ ./bench.md }

بنچ مارک سورس کوڈ اور پلاٹنگ اسکرپٹس کے لیے [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) دیکھیں۔
