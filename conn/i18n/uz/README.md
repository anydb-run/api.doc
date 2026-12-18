# conn

PostgreSQL va Valkey o'rtasida umumiy bo'lgan pastki qatlam aloqa dvigateli; to'liq dupleks mikro-partiya birlashtirish Leader-Follower quvuri, kalit asosida yagona uchuvchi aloqa yaratish kesh puli va cheklangan semaphore asosidagi aloqa pulini taqdim etadi.

To'liq dupleks soket o'qish-yozish, asinxron yozish birlashtirish, `@rt.pause()` orqali partiya tozalash, Leader-Follower javoblarni dekodlash va taqsimlash, parallel bekor qilishni o'tkazib yuborish hamda eksklyuziv tranzaksiya boshqaruvini bitta paket ichida jamlab, yuqori qatlam protokol klientlarini kadr tahlili va semantik qatlamga e'tibor qaratishga imkon beradi. Pastki qatlamning sirpanchiq oqimli o'qish buferi `ReadBuf` [buf](https://github.com/anydb-run/api/tree/main/buf) da joylashgan.

## Ishlatish namunasi

`moon.pkg` da import qiling:

```moonbit
import {
  "anydb/api/conn",
}
```

Transport qatlami va protokol kodlash-dekodlash adaptaterlari asosida umumiy to'liq dupleks quvur qurib, aloqa pulida tugsun manzili bo'yicha aloqalarni qayta ishlating:

```moonbit
// Codec orqali sorov va javob kadr oqimi protokolini moslashtiring
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// To'liq dupleks parallel ijro; ichki ravishda qo'shni sorov yozuvlarini avtomatik mikro-pakettga birlashtiradi
let reply = pipe.execute(wire_bytes, req)

// Manzil bo'yicha aloqalarni keshlaydi; parallel birinchi ulanishda avtomatik yagona uchuvchi birlashtiradi
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Lohiya va samaradorlik

- Mikro-partiya yozish birlashtirish: yozish muttasilligi to'sig'i ichida yuborishga tayyor kadr avval keshlanadi va `@rt.pause()` orqali joriy mikrovazifa jadvalli oraliqi bo'shatiladi; shu davrda parallel korrutinlar yuborgan xabarlarni yagona yozishga birlashtiradi. Yuqori chegara `WRITE_COALESCE_LIMIT` bilan cheklanadi, bu tizim chaqirishlari va chekka runtime o'zaro almashinuvlar sonini kamaytiradi
- Leader-Follower o'qishni yakunlash: bir vaqtni o'zi faqat bitta yetakchi korrutina transport oqimini o'qiydi, navbatboshi sorovga yuboradi yoki bekor qilingan sorovni o'tkazib yuboradi; yakunlash yoki chiqishdan oldin navbatdagi kutuvchini uyg'otadi, bu o'quvchilar orasidagi raqobat va quvurning noto'g'ri sinxronlashuvini oldin oladi
- Tranzaksiya eksklyuziv to'sig'i: `with_exclusive` tranzaksiya yoki partiya operatsiyasi yakunlan gunicha keyingi oddiy parallel sorovlar to'siladi, boshqa korrutinlar yozuvlari tranzaksiya oqimiga aralashishining oldini oladi

## Interfeyslar tavsifi

### Protokol adaptateri va to'liq dupleks quvur

- `Codec[Req, Resp]` va `StepResult[Resp]`: `feed`, `step`, `on_fatal` orqali bo'lingan ikkilik kirishni sorovning yakunlanishi aniqlashdan ajratadi; `StepResult` tarkibiga `NeedMore`, `Done(Resp)`, `Failed(Error)` kiradi
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: to'liq dupleks aloqa quvurini yaratadi
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: baytlar kesimini yoki to'g'ridan-to'g'ri umumiy `@buf.ByteBuf` ga yozib, javobni kutadi
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: eksklyuziv tranzaksiya to'sig'i, kadrni bitta qadamda surib yuborish va yozish navbati bo'shashini kutish
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: quvur holatini tekshirish va nosozliklarni yakunlash

### Aloqa puli va xatolarni tasniflash

- `Pool(is_closed~, close_conn~, closed_error~)`: kalit asosida yagona uchuvchi usulida qayta ishlatiladigan aloqa puli; `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()`, `length()` metodlarini taqdim etadi
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: semaphore asosidagi cheklangan aloqa puli; qaytarishda sog'lomlik tekshiruvini qo'llab-quvvatlaydi, `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()`, `close()` funksiyalarini taqdim etadi
- `classify_error(err)` va `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): pastki qatlam xatolarini yagona xato toifalariga tasniflaydi

Manba kodi va testlar [conn](https://github.com/anydb-run/api/tree/main/conn) da joylashgan.
