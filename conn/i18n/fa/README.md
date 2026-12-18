# conn

موتور اتصال زیرساختاری مشترک بین PostgreSQL و Valkey که پایپ‌لاین دوطرفه با ادغام میکرو‌بچ Leader-Follower، پیکره‌بندی کش اتصال بر پایه کلید با راه‌اندازی یکپارچه و پیکره‌بندی اتصال سِمافورِ محدود را فراهم می‌کند.

خواندن و نوشتن دوطرفه سوکت، ادغام نوشتن غیرهمزمان، تخلیه دسته‌ای با `@rt.pause()`، رمزگشایی و توزیع پاسخ Leader-Follower، لغو هم‌زمان و پرش از درخواست، و کنترل انحصاری تراکنش در یک بسته متمرکز می‌شوند تا کلاینت‌های پروتکلِ سطح بالا صرفاً بر تجزیه فریم و لایه سمانتیک تمرکز کنند. بافر خواندنی جریان‌ی لغزنده زیرساختاری `ReadBuf` در [buf](https://github.com/anydb-run/api/tree/main/buf) قرار دارد.

## نمونه استفاده

در `moon.pkg` وارد کنید:

```moonbit
import {
  "anydb/api/conn",
}
```

ساخت پایپ‌لاین دوطرفه عمومی بر پایه لایه انتقال و سازگارکننده رمزگذاری/رمزگشایی پروتکل، و بازنشانی اتصالات در پیکره‌بندی اتصال بر اساس آدرس گره:

```moonbit
// سازگاری جریان فریم درخواست و پاسخ از طریق Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// اجرای هم‌زمان دوطرفه؛ درون‌ساخت به‌طور خودکار نوشتن درخواست‌های مجاور را در میکرو‌بچ ادغام می‌کند
let reply = pipe.execute(wire_bytes, req)

// کش کردن اتصال بر اساس آدرس؛ اولین اتصال هم‌زمان به‌طور خودکار با راه‌اندازی یکپارچه (single-flight) ادغام می‌شود
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## طراحی و عملکرد

- ادغام میکرو‌بچ نوشتن: در بخش متقابل‌منع نوشتن، ابتدا فریم‌های آماده ارسال را در کش نگه می‌دارد و با `@rt.pause()` نوبت اجرای میکرو‌تسک فعلی را واگذار می‌کند، سپس پیام‌های ارسال‌شده توسط کوروتین‌های هم‌زمان در یک دور را در یک نوشتن واحد ترکیب می‌کند. سقف با `WRITE_COALESCE_LIMIT` محدود می‌شود تا فراخوانی‌های سیستم و رفت‌وبرگشت با زمان‌اجرای لبه کاهش یابد
- همگرایی خواندن Leader-Follower: در هر لحظه تنها یک کوروتین رهبر جریان انتقال را می‌خواند و پیام‌ها را به‌ترتیب به درخواست اول صف تحویل می‌دهد یا درخواست‌های لغوشده را کنار می‌گذارد. پیش از تکمیل یا خروج، منتظر بعدی را بیدار می‌کند تا از رقابت هم‌زمان خواننده‌ها و ناهم‌ترازی پایپ‌لاین جلوگیری شود
- کنترل انحصاری تراکنش: `with_exclusive` درخواست‌های هم‌زمان معمولی بعدی را تا زمان همگرایی تراکنش یا عملیات دسته‌ای مسدود می‌کند تا نوشته‌های کوروتین‌های دیگر در جریان تراکنش مخلوط نشود

## توضیح رابط

### سازگارکننده پروتکل و پایپ

- `Codec[Req, Resp]` و `StepResult[Resp]`: از طریق `feed`، `step` و `on_fatal` ورودی باینریِ تکه‌تکه را از تشخیص تکمیل درخواست جدا می‌کنند؛ `StepResult` شامل `NeedMore`، `Done(Resp)` و `Failed(Error)` است
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: خط لولهٔ اتصال تمام‌دوطرفه را ایجاد می‌کند
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: برش بایتی را ارسال می‌کند یا مستقیماً در `@buf.ByteBuf` مشترک می‌نویسد و منتظر پاسخ می‌ماند
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: گیت انحصاری تراکنش، پمپاژ تک‌مرحله‌ای فریم‌های فشاری و انتظار برای خالی شدن صف نوشتن
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: پرس‌وجوی وضعیت خط لوله و جمع‌بندی خطا

### استخر اتصال و دسته‌بندی خطا

- `Pool(is_closed~, close_conn~, closed_error~)`: استخر اتصال با استفادهٔ مجدد تک‌پروازی بر اساس کلید، ارائه‌دهندهٔ `acquire(key, open)`، `get_if_live(key)`، `invalidate(key)`، `close_all()`، `is_closed()` و `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: استخر اتصال کران‌دارِ قرض‌گیری و بازگرداندن مبتنی بر سمافور، با پشتیبانی از بررسی سلامت هنگام بازگرداندن و `with_conn(f)`، `idle_count()`، `total_count()`، `is_closed()` و `close()`
- `classify_error(err)` و `ErrKind` (`Closed`، `Timeout`، `Transport(String)`، `Other`): خطاهای لایهٔ پایین را در دسته‌های خطای یکپارچه طبقه‌بندی می‌کند

کد منبع و آزمون‌ها را در [conn](https://github.com/anydb-run/api/tree/main/conn) ببینید.
