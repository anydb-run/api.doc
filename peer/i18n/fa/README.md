# peer

کتابخانه‌ای عمومی برای مدیریت اتصال با دسترس‌پذیری بالا روی چند همتا؛ انتخاب استراتژی تعادل بار، بازگشت نمایی با خنک‌سازی و قطع مدار، ادغام اتصال مجدد تک‌پرواز، برقراری اتصال با هم‌زمان‌سازی متناوب و جابه‌جایی توان‌پذیر ایمن را فراهم می‌کند.

برای سناریوهایی که چند گرهٔ همتای PostgreSQL، Valkey یا هر گرهٔ سمت‌سرور بدون حالت وجود دارد؛ مدیریت اتصال از استراتژی‌های ایمنی خواندن و نوشتن جدا شده است: تنها در صورتی که فراخواننده به‌صراحت توان‌پذیری عملیات را با `retry=true` مشخص کند و علت شکست، قطع لایهٔ انتقال باشد، اتصال مجدد و تلاش دوباره انجام می‌شود تا از اجرای دوبارهٔ بی‌صدای دستورات نوشتن جلوگیری شود.

## نمونهٔ استفاده

در `moon.pkg` وارد کنید:

```moonbit
import {
  "anydb/api/peer",
}
```

فهرست همتاها، استراتژی چرخش میانگین‌دار هموار و تأخیر هم‌زمان‌سازی متناوب را پیکربندی کنید:

```moonbit
// تجزیهٔ رشتهٔ همتا (در صورتی که پورت به‌صراحت مشخص نشده باشد، از default_port استفاده می‌شود)
let p1 = @peer.Peer::parse("10.0.0.1:6379", default_port=6379, weight=2)
let p2 = @peer.Peer::parse("10.0.0.2", default_port=6379, weight=1)

let conf = @peer.PeerConfig(
  [p1, p2],
  balance=@peer.Balance::RoundRobin,
  hedge_ms=50,
)
let mgr = @peer.PeerManager::connect(
  conf,
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  peer => open_backend(peer),
)
defer mgr.close()

// فقط برای عملیات فقط‌خواندن یا توان‌پذیر، retry=true را فعال کنید تا پس از قطع اتصال، به همتای بعدی جابه‌جا شده و دوباره تلاش شود
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## الگوریتم‌ها و عملکرد

- تعادل بار: `Order` در حالت وزن‌های مساوی و نبود گرهٔ در حال خنک‌سازی، مسیر سریع را بدون مرتب‌سازی اجرا می‌کند؛ `RoundRobin` چرخش میانگین‌دار هموار و مسیر ثابت تک‌گره را پیاده‌سازی می‌کند و ترافیک با وزن بالا را بر اساس سطوح اولویت‌بندی یکنواخت توزیع می‌کند؛ `Random` بر پایهٔ نمونه‌برداری تجمیعی وزن‌های غیرصفر عمل می‌کند
- بازگشت نمایی با خنک‌سازی: همتاهایی که به‌توالی شکست می‌خورند با زمان خنک‌سازی دو برابرشونده کنار گذاشته می‌شوند؛ سقف آن با `max_cooldown_ms` محدود است و پس از موفقیت در اتصال مجدد، شمارندهٔ خنک‌سازی بازنشانی می‌شود
- هم‌زمان‌سازی متناوب برای برقراری اتصال: وقتی `hedge_ms` مثبت باشد، اگر اتصال اصلی پس از عبور از آستانهٔ هم‌زمان‌سازی هنوز برقرار نشده باشد، گرهٔ پشتیبان زودتر فعال شده و در برقراری اتصال رقابت می‌کند؛ گره‌ای که زودتر موفق شود، اتصال را تحویل می‌گیرد و شاخهٔ کندتر لغو می‌شود
- اتصال مجدد تک‌پرواز هم‌زمان: با استفاده از [singleflight](https://github.com/anydb-run/api/tree/main/singleflight)، وقتی چند هم‌زمان‌کننده هم‌زمان قطع اتصال و اتصال مجدد را آغاز کنند، به‌طور خودکار در یک برقراری اتصال ادغام می‌شوند

## توضیح رابط

### تجزیه و استراتژی انتخاب گره‌ها

- `Peer(host, port, weight?, priority?)`، `Peer::parse(raw, default_port~, weight?, priority?)` و `Peer::parse_many(raws, default_port~, weight?, priority?)` گره‌های همتا را تعریف و به‌صورت دسته‌ای تحلیل می‌کنند و از فرمت‌های IPv4، نام دامنه و `[IPv6]:port` پشتیبانی می‌کنند.
- `Balance`：`Order`، `Random` و `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`：`select()`، `at(idx)` / `get(idx)`، `length()`، `mark_fail(idx)` و `mark_ok(idx)`

### مدیریت اتصال هج و مدیر اتصال

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`：مجموعه گره‌های همتا و پیکربندی بازگشت و هج
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)` بر اساس `PeerSet`، ترتیب شروع یا هج هم‌زمان شماره‌گیری را انجام می‌دهد
- `PeerManager[C]`：`connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`، `acquire()`، `run_with_retry(retry~, is_transport_err, f)`، `reconnect()`، `active_peer()`، `is_closed()` و `close()`
- `PeerError`：`InvalidPeerConfig(String)`، `NoAvailablePeer(String)` و `PeerClosed`، دارای روش `message()`

## آزمایش محلی با کانتینر

می‌توان با استفاده از پیکربندی کانتینر موجود در پوشه، از کار افتادن گره‌ها و سوئیچ‌کردن لحظه‌ای را شبیه‌سازی کرد؛ به [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml) مراجعه کنید.
