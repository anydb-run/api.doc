# bench

Leabharlann tacaíochta micre-thionchair feidhmíochta atá roinnte trasna fhoipicí, a sholáthraíonn táscairí meáchain oithriúla, tógálaithe sonraí tástála dheimhneacha, agus uirlisí formáidaithe méid JSON, ag tacáil le spriocphointí Native, Wasm, Wasm-GC agus JS.

## Sampla Úsáide

Iolraigh i `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Úsáid an táscairí meáchain oithriúil chun am na gcarnáltaí shioncronaigh agus asioncronacha a thomhas, agus aschur méid struchtúrtha aontaithe:

```moonbit
// Ullamaigh slís ionchuir dheimhneach agus rith an táscaireacht mhicre-thionchair oithriúil
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Aschur méid JSON i bhfoirm rith bíte
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Míniú Eangaire

### Táscaireacht Mheáchain Oithriúil

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: Calbraíonn sé líon na gcúrsaí trí theolach amháin nó buiséad ama, agus filltear `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`：Tomhais an meánach ama micreashoicindí ar gach babhta den lód oibre asioncronaigh

### Sonraí cinntitheacha agus táscairí JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`：Gin sraith bhiteanna bréagrandamacha in-athdhéanta trasna thástálacha tagarmhairc
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`：Cruthaigh oibjeacht JSON chaighdeánach torthaí tagarmhairc

Féach ar an bhfóinsechód agus ar na tástálacha in [bench](https://atomgit.com/anydb/api/tree/main/bench).
