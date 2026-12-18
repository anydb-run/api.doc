# anydb/icode

Native (LLVM) ਅਤੇ Wasm-GC ਦੋਵੇਂ ਟਾਰਗਟ ਲਈ MoonBit ਕਾਲਮ-ਅਧਾਰਿਤ ਬਾਈਨਰੀ ਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਅਤੇ ਡੀ-ਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਲਾਇਬ੍ਰੇਰੀ, ਜੋ Rust ਵਰਜਨ `icode` ਅਤੇ JS ਵਰਜਨ `@i18n.site/icode` ਨਾਲ ਲਿਟਲ-ਐਂਡੀਅਨ ਵਾਇਰ ਪ੍ਰੋਟੋਕੋਲ 'ਤੇ ਬਾਈਟ-ਬਾਈਟ ਸੰਗਤੀ ਰੱਖਦੀ ਹੈ।

ਇੱਕੋ ਕਿਸਮ ਦੇ ਫੀਲਡਾਂ ਨੂੰ ਕਾਲਮ ਦੁਆਰਾ ਦੁਬਾਰਾ ਸੰਗਠਿਤ ਕੀਤਾ ਜਾਂਦਾ ਹੈ, ਬਿੱਟ ਕੰਪ੍ਰੈਸ਼ਨ, PFOR ਅਤਿਅਥਿਕ ਟੈਂਪ੍ਰਿੰਗ, ਸਟ੍ਰਿੰਗ ਸੈਗਮੈਂਟਿਡ ਡਿਕਸ਼ਨਰੀ ਅਤੇ v128 SIMD / ਸਕੈਲਰ ਚੈਨਲਾਂ ਦੇ ਸੰਜੋਗ ਨਾਲ, ਉੱਚ ਥਰੁਪੁੱਟ ਅਤੇ ਘੱਟ ਕੋਡਿੰਗ ਆਕਾਰ ਦੋਵਾਂ ਨੂੰ ਸੰਤੁਲਿਤ ਕਰਦਾ ਹੈ।

## ਇੰਸਟਾਲੇਸ਼ਨ ਅਤੇ ਕਨਫੀਗਰੇਸ਼ਨ

ਪ੍ਰੋਜੈਕਟ ਵਿੱਚ ਰਨਟਾਈਮ ਨਿਰਭਰਤਾ ਜੋੜੋ ਅਤੇ ਕੋਡ ਜਨਰੇਸ਼ਨ ਕਮਾਂਡ-ਲਾਈਨ ਟੂਲ ਇੰਸਟਾਲ ਕਰੋ:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

ਜਿਸ ਪੈਕੇਜ ਡਾਇਰੈਕਟਰੀ ਵਿੱਚ ਐਨਕੋਡਿੰਗ-ਡੀਕੋਡਿੰਗ ਦੀ ਲੋੜ ਹੈ, ਉਸ ਵਿੱਚ `moon.pkg` ਕਾਨਫ਼ਿਗਰ ਕਰੋ (MoonBit ਬਾਹਰੀ ਟੂਲ ਐਟ੍ਰਿਬਿਊਟ ਨੇਮਸਪੇਸ `#icode.*` ਦੀ ਵਰਤੋਂ ਕਰਦਿਆਂ, ਕੰਪਾਇਲਰ ਕੋਈ ਚੇਤਾਵਨੀ ਨਹੀਂ ਦਿੰਦਾ, ਕਿਸੇ ਵੀ ਚੇਤਾਵਨੀ ਨੂੰ ਬੰਦ ਕਰਨ ਦੀ ਲੋੜ ਨਹੀਂ):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## ਤੇਜ਼ ਸ਼ੁਰੂਆਤ

ਸਟਰਕਚਰ ਜਾਂ ਐਨਿਊਮ ਉੱਤੇ `#icode._` ਲਗਾਓ (ਜਾਂ ਵੱਖਰੇ ਤੌਰ `#icode.encode` / `#icode.decode` ਲਗਾਓ):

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

`icode-gen` ਚਲਾਓ ਤਾਂ ਜੋ ਉਸੇ ਡਾਇਰੈਕਟਰੀ ਵਿੱਚ `*.icode.mbt` ਐਂਕੋਡਿੰਗ/ਡੀਕੋਡਿੰਗ ਕੋਡ ਪੈਦਾ ਹੋਵੇ (CI ਪ੍ਰਮਾਣਨ ਮੋਡ ਵਿੱਚ `icode-gen --check` ਵਰਤੋ):

```bash
icode-gen
icode-gen --check
```

ਬਿਜ਼ਨਸ ਕੋਡ ਵਿੱਚ ਸਿੱਧਾ ਸੀਰੀਅਲਾਈਜ਼ ਜਾਂ ਡੀ-ਸੀਰੀਅਲਾਈਜ਼ ਕਰੋ:

```moonbit
// ਸਿੱਧਾ ਐਂਕੋਡਿੰਗ ਅਤੇ ਡੀਕੋਡਿੰਗ
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// ਆਉਟਪੁੱਟ ਬਫ਼ਰ ਦੁਬਾਰਾ ਵਰਤਣ ਨਾਲ ਮੈਮੋਰੀ ਅਲੌਕੇਸ਼ਨ ਘਟਾਓ
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// ਕਸਟਮ ਡੀਕੋਡ ਲੰਬਾਈ ਸਿਧਾਂਤੀ ਸੀਮਾ (ਵਿਰੋਧੀ ਵਿਗਾੜੀ ਡਾਟਾ ਠੇਕੇ ਹੋਣ ਤੋਂ ਬਚਾਓ)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## ਮੋਡਿਊਲ ਬਣਤਰ

- `anydb/icode/lib`: ਮੁੱਖ ਕਾਲਮ-ਅਧਾਰਿਤ ਬਾਈਨਰੀ ਰਨਟਾਈਮ (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD ਅਤੇ ਸਕੈਲਰ ਕੰਪ੍ਰੈਸ਼ਨ ਡੀਕੋਡਰ)
- `anydb/icode/ast`: `moonbitlang/parser` ਉੱਤੇ ਆਧਾਰਿਤ `#icode.*` ਸਿੰਟੈਕਸ ਪਾਰਸਿੰਗ ਅਤੇ ਕੋਡ ਜਨਰੇਸ਼ਨ ਲਾਇਬ੍ਰੇਰੀ
- `anydb/icode/icode-gen`: ਸੁਤੰਤਰ ਚਲਣਯੋਗ ਕੋਡ ਜਨਰੇਸ਼ਨ ਟੂਲ `icode-gen`, ਜੋ ਸੋਰਸ ਕੋਡ ਸਕੈਨ ਕਰਦਾ ਅਤੇ `*.icode.mbt` ਪੈਦਾ ਕਰਦਾ ਹੈ

## ਪ੍ਰਧਾਨਪਤਾ ਪ੍ਰਮਾਣਨ

`log`, `mesh`, `minecraft_savedata`, `mk48` ਚਾਰ ਸੈੱਟ ਬੇਂਚਮਾਰਕਾਂ ਦੇ ਅਧਾਰ 'ਤੇ, Native (Apple M2 Max) ਅਤੇ Wasm-GC (moonrun release) 'ਤੇ ਔਪਰਿਕ `moonbitlang/protobuf` ਅਤੇ `@json` ਦੀ ਤੁਲਨਾ:

- `moonbitlang/protobuf` ਦੇ ਮੁਕਾਬਲੇ: ਦੋਹਾਂ ਟਾਰਗੇਟਾਂ ਲਈ ਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਦਾ ਜਿਓਮੈਟ੍ਰਿਕ ਔਸਤ ਥ੍ਰੁਪੁੱਟ 16.5x ਵਧਿਆ (Native 31.0x, Wasm-GC 8.8x), ਡੀਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ 10.8x ਵਧਿਆ (Native 8.9x, Wasm-GC 13.0x), ਮੂਲ ਆਕਾਰ 57.5% ਘਟਿਆ
- `core/json` ਦੇ ਮੁਕਾਬਲੇ: ਦੋਹਾਂ ਟਾਰਗੇਟਾਂ ਲਈ ਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਦਾ ਜਿਓਮੈਟ੍ਰਿਕ ਔਸਤ ਥ੍ਰੁਪੁੱਟ 23.6x ਵਧਿਆ (Native 33.1x, Wasm-GC 16.8x), ਡੀਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ 28.8x ਵਧਿਆ (Native 26.7x, Wasm-GC 31.1x), ਮੂਲ ਆਕਾਰ 87.6% ਘਟਿਆ

![MoonBit ਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਅਤੇ ਡੀਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਥ੍ਰੁਪੁੱਟ ਦੀ ਤੁਲਨਾ (Native ਅਤੇ Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit ਕੋਡਿੰਗ ਆਕਾਰ ਤੁਲਨਾ (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
