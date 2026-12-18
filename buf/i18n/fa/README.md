# buf

کتابخانهٔ بافر بایتی مقیاس‌پذیر با انتقال صفر، بافر خواندن جریان‌ای لغزان و خواندن/نوشتن اعداد صحیح با ترتیب بایت کم‌ارزش‌اول و پرارزش‌اول، که هم‌زمان اهداف Native، Wasm-GC، Wasm و JS را پشتیبانی می‌کند.

از `FixedArray[Byte]` به‌عنوان ذخیره‌سازی پیوستهٔ سطح پایین استفاده می‌کند؛ سمت نوشتن، `ByteBuf` امکان نوشتن هم‌خط اعداد صحیح و بازنویسی در محل را فراهم می‌کند و سمت خواندن، `ReadBuf` پنجرهٔ لغزنده با زمان خطی میانگین و بازیابی اعداد صحیح، ASCII، UTF-8 و جداکننده‌های سطر با انتقال صفر را ارائه می‌دهد؛ همچنین هنگام آزاد‌شدن، بافر را کوچک‌تر کرده و حافظه را پس می‌دهد.

## نمونه استفاده

در `moon.pkg` وارد کنید:

```moonbit
import {
  "anydb/api/buf",
}
```

از `ByteBuf` برای ساخت پیام باینری و بازگشت به محل درج طول استفاده کنید و با `ReadBuf` بسته‌های داده را به‌صورت جریان‌ای تجزیه کنید:

```moonbit
// بافر نوشتن را بر اساس ظرفیت پیشنهادی ایجاد کنید و شناسه، طول جای‌نگار و بار مفید را به‌ترتیب بنویسید
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// با استفاده از بافر خواندن لغزان، فیلدها و جداکننده‌های سطر را به‌تدریج بخوانید
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## توضیحات رابط

### بافر نوشتن

- `ByteBuf(capacity?)`: بافر نوشتن را با ظرفیت اولیهٔ اختیاری ایجاد می‌کند
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: تعداد بایت‌های نوشته‌شده، ظرفیت سطح پایین و `FixedArray[Byte]` را گزارش می‌دهند
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: بافر را بازنشانی می‌کنند، طول آن را تنظیم می‌کنند یا هنگام آزاد‌بودن، آن را کوچک‌تر می‌سازند
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: یک بایت، قطعهٔ آرایهٔ با طول ثابت، `BytesView`، متن UTF-8 و عدد صحیح ده‌دهی بدون تخصیص را الحاق می‌کنند
- `utf8_byte_length(text)`: طول UTF-8 متن را بدون تخصیص محاسبه می‌کند؛ این طول با خروجی بایتی `write_string_utf8` یکسان است
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: الحاق اعداد صحیح کم‌ارزش‌اول و بازنویسی در محل
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: الحاق اعداد صحیح پرارزش‌اول و بازنویسی در محل
- `view()` / `to_bytes()`: `BytesView` با انتقال صفر از محدودهٔ نوشته‌شده برمی‌گردانند یا `Bytes` تغییرناپذیر صادر می‌کنند

### بافر خواندن لغزان

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: بافر خواندن جریان‌ای با ظرفیت دائمی و سقف بازیابی هنگام آزاد‌بودن ایجاد می‌کند
- `push(chunk)` / `consume(n)` / `clear()`: بخش جدید را اضافه می‌کنند، پنجرهٔ مصرف را جلو می‌برند و پس از صفرشدن مصرف پس از عبور از سقف، بافر را به ظرفیت دائمی کوچک‌تر می‌کنند
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: پنجرهٔ خوانده‌نشده را گزارش می‌دهند و امکان خواندن با نمایه، برش با انتقال صفر و استخراج بایت را فراهم می‌کنند
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: خواندن اعداد صحیح پرارزش‌اول و کم‌ارزش‌اول بدون کپی
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: تجزیهٔ عدد صحیح ده‌دهی ASCII با علامت بر پایهٔ SWAR بدون تخصیص، همراه با بررسی سرریز
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: بررسی ASCII با انتقال صفر، مقایسهٔ نادیده‌گرفته‌شدهٔ بزرگی/کوچکی حروف و رمزگشایی رشته
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: یافتن موقعیت یک بایت، CRLF و سطر خالی

### ابزارهای بافر ثابت و تبدیل بایت‌های متنی

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: خواندن عدد صحیح در جابه‌جایی مشخص داخل `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: خواندن و نوشتن مستقیم کم‌ارزش‌اول روی `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: تبدیل دوطرفه بین بایت‌های Latin-1 و رشتهٔ JS تک‌بایتی

## ارزیابی عملکرد

${ ./bench.md }

کد منبع ارزیابی و اسکریپت‌های رسم نمودار را در [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) ببینید.
