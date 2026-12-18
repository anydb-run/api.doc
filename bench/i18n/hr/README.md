# bench

Pomoćna biblioteka za mikrobenchmarke performansi koja se dijeli među podpaketima; pruža adaptivni medijanski tajmer, deterministički generator testnih podataka i alat za formatiranje JSON metrika, uz podršku za ciljeve Native, Wasm, Wasm-GC i JS.

## Primjer upotrebe

Uključite u `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Mjerite trajanje sinhronih i asinkronih jezgera pomoću adaptivnog medijanskog tajmera te izlazite ujednačene strukturirane metrike:

```moonbit
// Pripremite deterministički ulazni rez i izvršite adaptivno mjerenje mikrobenchmarka
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Izlazite JSON metrike u formatu protoka po bajtu
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Opis sučelja

### Adaptivno medijansko mjerenje vremena

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: kalibrira broj iteracija jednom fazom zagrijavanja ili vremenskim proračunom te vraća `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: mjeri medijansko trajanje u mikrosekundama po rundi asinkronog radnog opterećenja

### Deterministički podaci i JSON metrike

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: generira ponovljive pseudoslučajne nizove bajtova među benchmark testovima
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: izrađuje standardni JSON objekt rezultata benchmarka

Izvorni kod i testovi dostupni su u [bench](https://atomgit.com/anydb/api/tree/main/bench).
