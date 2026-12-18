# anydb/icode

Native (LLVM) ഉം Wasm-GC ഉം എന്നീ ഇരട്ട ലക്ഷ്യങ്ങളിലേക്കുള്ള MoonBit കോളം-ബേസ്ഡ് ബൈനറി സീരിയലൈസേഷൻ ഡീസീരിയലൈസേഷൻ ലൈബ്രറി; Rust `icode` ഉം JS `@i18n.site/icode` ഉം എന്നിവയുമായി ലിറ്റിൽ-എൻഡിയൻ വയർ പ്രോട്ടോക്കോളിൽ ബൈറ്റ്-ബൈ-ബൈറ്റ് സാമ്യം നിലനിർത്തുന്നു.

ഒരേപോലെ ആയ ഫീൽഡുകൾ കോളങ്ങളായി പുനഃസംഘടന ചെയ്ത്, ബിറ്റ് കംപ്രഷൻ, PFOR ഇക്സപ്ഷൻ പാച്ചിംഗ്, സ്ട്രിംഗ് സെഗ്മെന്റ് ഡിക്ഷണറി, v128 SIMD / സ്കാലർ ചാനലുകൾ എന്നിവയോടൊപ്പം, ഉയർന്ന ത്രെപ്പുട്ടും കുറഞ്ഞ എൻകോഡഡ് വലിപ്പവും എന്നിവയിലുള്ള സന്തുലിതാവസ്ഥ നിലനിർത്തുന്നു.

## ഇൻസ്റ്റാളേഷനും കോൺഫിഗുറേഷനും

പ്രോജക്റ്റിൽ റൺടൈം ഡിപെൻഡൻസി ചേർക്കുക കൂടാതെ കോഡ് ജനറേഷൻ കമാൻഡ് ലൈൻ ടൂൾ ഇൻസ്റ്റാൾ ചെയ്യുക:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

കോഡ് എൻകോഡ്/ഡീകോഡ് ചെയ്യേണ്ട പാക്കേജ് ഡയറക്ടറിയിൽ `moon.pkg` കോൺഫിഗർ ചെയ്യുക (MoonBit ബാഹ്യ ടൂൾ പ്രോപ്പർട്ടി നെയിംസ്പേസായ `#icode.*` ഉപയോഗിക്കുക; കമ്പൈലർ മൂല്യ വാർണിംഗുകളും ഇല്ല, ഏതെങ്കിലും അലേർട്ടുകളെ ഓഫ് ചെയ്യാനും ആവശ്യമില്ല):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## ക്വിക്ക് സ്റ്റാർട്ട്

സ്ട്രക്ചറിനോ എന്യൂമറ്റിനോ `#icode._` എന്ന് അനോട്ടേറ്റ് ചെയ്യുക (അല്ലെങ്കിൽ `#icode.encode` / `#icode.decode` വെവ്വേറെ അനോട്ടേറ്റ് ചെയ്യുക):

```moonbit
#icode._
pub enum Kind {
  Sensor
  Gateway
}

#icode._
pub struct Metric {
  id : UInt
  kind : Kind
  label : String
  value : Float
}
```

`icode-gen` റൺ ചെയ്ത് അതേ ഡയറക്ടറിയുടെ `*.icode.mbt` എൻകോഡിംഗ്/ഡീകോഡിംഗ് കോഡ് ജനറേറ്റ് ചെയ്യുക (CI പരിശോധന മോഡിൽ `icode-gen --check` ഉപയോഗിക്കുക):

```bash
icode-gen
icode-gen --check
```

ബിസിനസ് കോഡിൽ നേരിട്ട് സീരിയലൈസ് ചെയ്യുകയോ ഡീസീരിയലൈസ് ചെയ്യുകയോ:

```moonbit
// നേരിട്ട് എൻകോഡിംഗും ഡീകോഡിംഗും
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// ഔട്ട്പുട്ട് ബഫർ പുനർഉപയോഗിച്ച് മെമ്മറി അലോക്കേഷൻ കുറയ്ക്കുക
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// ഡീകോഡിംഗ് ദൈർഘ്യ പരിധി പ്രത്യേകം നിർവചിക്കുക (ദുഷ്ടപരമായ വികൃത ഇൻപുട്ടിൽ നിന്ന് സംരക്ഷിക്കാനായി)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## മോഡ്യൂൾ ഘടന

- `anydb/icode/lib`: കോർ കോളം-അടിസ്ഥാന ബൈനറി റൺ‌ടൈം (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD-ഉം സ്കെയിലാർ കംപ്രഷൻ ഡീകോഡറുകളും)
- `anydb/icode/ast`: `moonbitlang/parser` അടിസ്ഥാനമാക്കിയുള്ള `#icode.*` സിന്റാക്സ് പാർസിങ്ങിനും കോഡ് ജനറേഷനുമുള്ള ലൈബ്രറി
- `anydb/icode/icode-gen`: സ്വതന്ത്ര എക്സിക്യൂട്ടബിൾ കോഡ് ജനറേറ്റർ ടൂളായ `icode-gen`; സോഴ്സ് കോഡ് സ്കാൻ ചെയ്ത് `*.icode.mbt` ജനറേറ്റ് ചെയ്യുന്നു

## പ്രകടന മൂല്യനിർണയം

`log`, `mesh`, `minecraft_savedata`, `mk48` എന്നീ നാല് ബെഞ്ച്മാർക്ക് ഗ്രൂപ്പുകൾ അടിസ്ഥാനമാക്കി, Native (Apple M2 Max)-ഉം Wasm-GC (moonrun release)-ഉം പരിസരങ്ങളിൽ ഔദ്യോഗിക `moonbitlang/protobuf`-ഉം `@json`-ഉം താരതമ്യം:

- `moonbitlang/protobuf`-നെ അപേക്ഷിച്ച്: ഡ്യുവൽ-ടാർഗറ്റ് സീരിയലൈസേഷന്റെ ജ്യാമിതീയ ശരാശരി ത്രൂപ്പുട്ട് 16.5x ഉയർന്നു (Native 31.0x, Wasm-GC 8.8x); ഡീസീരിയലൈസേഷൻ 10.8x ഉയർന്നു (Native 8.9x, Wasm-GC 13.0x); ഒറിജിനൽ വലുപ്പം 57.5% കുറഞ്ഞു
- `core/json`-നെ അപേക്ഷിച്ച്: ഡ്യുവൽ-ടാർഗറ്റ് സീരിയലൈസേഷന്റെ ജ്യാമിതീയ ശരാശരി ത്രൂപ്പുട്ട് 23.6x ഉയർന്നു (Native 33.1x, Wasm-GC 16.8x); ഡീസീരിയലൈസേഷൻ 28.8x ഉയർന്നു (Native 26.7x, Wasm-GC 31.1x); ഒറിജിനൽ വലുപ്പം 87.6% കുറഞ്ഞു

![MoonBit സീരിയലൈസേഷനും ഡീസീരിയലൈസേഷനുമുള്ള ത്രൂപ്പുട്ട് താരതമ്യം (Native-ഉം Wasm-GC-ഉം)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit എൻകോഡിംഗ് വോള്യൂം താരതമ്യം (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
