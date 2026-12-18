# bench

സബ്‌പാക്കുകൾക്കിടയിൽ പങ്കിടുന്ന പ്രകടന മൈക്രോ-ബഞ്ച്‌മാർക്ക് സഹായ ലൈബ്രറി, അഡാപ്റ്റീവ് മെഡിയൻ ടൈമർ, നിശ്ചിത ടെസ്റ്റ് ഡാറ്റാ ബിൽഡർ, JSON സൂചക ഫോർമാറ്റർ എന്നിവ നൽകുന്നു, Native, Wasm, Wasm-GC, JS ടാർഗറ്റുകൾ പിന്തുണയ്ക്കുന്നു.

## ഉപയോഗ ഉദാഹരണം

`moon.pkg`-ൽ ഉൾപ്പെടുത്തുക:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

അഡാപ്റ്റീവ് മെഡിയൻ ടൈമർ ഉപയോഗിച്ച് സിംക്രണീകൃതവും അസിംക്രണീകൃതവുമായ കേർണൽ സമയം അളക്കുകയും ഏകീകൃത ഘടനാപരമായ സൂചകങ്ങൾ പുറത്തുവിടുകയും ചെയ്യുക:

```moonbit
// നിശ്ചിത ഇൻപുട്ട് സ്ലൈസുകൾ തയ്യാറാക്കി അഡാപ്റ്റീവ് മൈക്രോ-ബഞ്ച്‌മാർക്ക് ടൈമിംഗ് നടത്തുക
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// ബൈറ്റ് ത്രൂപ്പുട് രൂപത്തിൽ JSON സൂചകങ്ങൾ പുറത്തുവിടുക
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## ഇന്റർഫേസ് വിവരണം

### അഡാപ്റ്റീവ് മെഡിയൻ ടൈമിംഗ്

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`：ഒരൊറ്റ പ്രീഹീറ്റ് അല്ലെങ്കിൽ സമയ ബജറ്റ് വഴി ഇടർഷൻ എണ്ണം ക്രമീകരിച്ച് `(median_us, xor_sink)` തിരികെ നൽകുന്നു
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`：അസിംക്രണീകൃത വർക്ക്‌ലോഡിന്റെ ഓരോ റൗണ്ടിലെയും മെഡിയൻ മൈക്രോസെക്കൻഡ് സമയം അളക്കുന്നു

### നിശ്ചിത ഡാറ്റയും JSON സൂചകങ്ങളും

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`：ബഞ്ച്‌മാർക്ക് ടെസ്റ്റുകൾക്കിടയിൽ പുനരുൽപ്പാദിപ്പിക്കാവുന്ന സ്യൂഡോ-റാൻഡം ബൈറ്റ് ശ്രേണികൾ സൃഷ്ടിക്കുന്നു
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`：സ്റ്റാൻഡേർഡ് ബഞ്ച്‌മാർക്ക് ഫല JSON ഓബ്ജക്റ്റുകൾ നിർമ്മിക്കുന്നു

സോഴ്സ് കോഡും ടെസ്റ്റുകളും [bench](https://atomgit.com/anydb/api/tree/main/bench) കാണുക.
