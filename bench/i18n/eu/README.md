# bench

Subpaket artean partekatutako errendimendu-mikroproba laguntzailearen liburutegia; denbora-erloju mediano adaptatiboa, proba-datu zehatzak eraikitzeko tresna eta JSON neurrien formatu-tresna eskaintzen ditu, eta Native, Wasm, Wasm-GC eta JS helburuak onartzen ditu.

## Erabilera-adibidea

`moon.pkg` fitxategian sartu:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Erabili denbora-erloju mediano adaptatiboa nukleo sinkrono eta asinkronoen denbora neurtzeko, eta neurri egituratu bateratuak atera:

```moonbit
// Prepara sarrera-ekoak zehatzak eta exekutatu mikroproba denbora-erloju adaptatiboa
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Atera JSON neurriak byte-ko zama-ahalmenaren formatuan
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Interfazearen azalpena

### Denbora-erloju mediano adaptatiboa

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: behin berotze baten edo denbora-aurrekontu baten bidez iterazio-kopurua kalibratzen du, eta `(median_us, xor_sink)` itzultzen du
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: karga asinkronoaren ziklo bakoitzeko mediana mikrosegundoko denbora neurtzen du

### Datu zehatzak eta JSON neurriak

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: mikroproba artean errepikagarriak diren byte-sekuentzia pseudoinkak sortzen ditu
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: oinarrizko emaitzen JSON objektu estandarrak sortzen ditu

Iturburu-kodea eta probak [bench](https://atomgit.com/anydb/api/tree/main/bench) linkean daude.
