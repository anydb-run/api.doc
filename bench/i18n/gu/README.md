# bench

સબ-પેક વચ્ચે શેર થતી પ્રદર્શન માઇક્રો-બેન્ચમાર્કિંગ સહાયક લાઇબ્રેરી, જે આધારિત મધ્યાંક ટાઇમર, નિશ્ચિત ટેસ્ટ ડેટા બિલ્ડર અને JSON મેટ્રિક ફોર્મેટિંગ ટૂલ પૂરી પાડે છે, Native, Wasm, Wasm-GC અને JS ટાર્ગેટ્સનું સમર્થન કરે છે.

## ઉપયોગનું ઉદાહરણ

`moon.pkg` માં રસીદ કરવું:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

આધેરી મધ્યાંક ટાઈમરનો ઉપયોગ કરીને સિંક્રનિયસ અને એસિંક્રનિયસ કોરનો સમય માપો, અને એકમીકૃત સ્ટ્રક્ચરેડ મેટ્રિક્સ નીકાસો:

```moonbit
// નિશ્ચિત ઇનપુટ સ્લાઇસ તૈયાર કરો અને આધેરી માઈક્રો-બેન્ચમાર્ક ટાઈમિંગ ચલાવો
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// બાઇટ થ્રુપુટ ફોર્મેટ પ્રમાણે JSON મેટ્રિક્સ નીકાસો
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## ઇન્ટરફેસ વર્ણન

### આધેરી મધ્યાંક ટાઈમિંગ

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`：એક અવખતની વોર્મ-અપ અથવા સમય બજેટ દ્વારા પુનરાવર્તિઓની સંખ્યા કેલિબ્રેટ કરો અને `(median_us, xor_sink)` પરત કરો
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`：એસિંક્રનિયસ વર્કલોડના દરેક રાઉન્ડનો મધ્યાંક માઇક્રોસેકન્ડ ખર્ચ માપો

### નિશ્ચિત ડેટા અને JSON મેટ્રિક્સ

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`：બેન્ચમાર્ક ટેસ્ટિંગમાં પ્રતિ-વર્ત્ય પસૂડો-રેન્ડમ બાઇટ શ્રેણી બનાવો
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`：માનક બેન્ચમાર્ક પરિણામ JSON નીતિ બનાવો

સ્રોત કોડ અને ટેસ્ટ [bench](https://atomgit.com/anydb/api/tree/main/bench) માં જુઓ.
