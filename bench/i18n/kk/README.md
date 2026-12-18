# bench

Под-пакеттер арасында бөлісілетін өнімділік микро-өлшеу көмекші кітапханасы, бейімделгіш медиана уақыт өлшегі, детерминистік тесттік деректер құрылысшысы және JSON көрсеткіштерін пішімдеу құралдарын ұсынады; Native, Wasm, Wasm-GC және JS нысандарын қолдайды.

## Қолдану мысалы

`moon.pkg` ірімдісіне енгізу:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Бейімделгіш медиана уақыт өлшегі арқылы синхронды және асинхронды ядролық жұмыс уақытын өлшей отырып, біріктірілген құрылымды көрсеткіштерді шығарады:

```moonbit
// Детерминистік кіріс тізбегін дайындап, бейімделгіш микро-өлшеуді орындау
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Байт өткізгіштік пішімі бойынша JSON көрсеткіштерін шығару
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Интерфейс сипаттамасы

### Бейімделгіш медиана уақыт өлшеу

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: Бір ретті жылыту немесе уақыт қорытындысы арқылы итерация санын келісіп, `(median_us, xor_sink)` қайтарады
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: Асинхронды жүктеменің әр айналымдағы медиана микросекундтық жұмыс уақытын өлшейді

### Детерминистік деректер және JSON көрсеткіштері

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: Микро-өлшеулер арасында қайталанатын жалған кездейсоқ байт тізбектерін генерлейді
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: Стандартты өлшеу нәтижесі JSON объектісін құрайды

Код көзі мен тесттер [bench](https://atomgit.com/anydb/api/tree/main/bench) бөлімінде орналасқан.
