# captcha

ਲਾਈਟ-ਫਲੋ ਪਾਰਟੀਕਲ ਕਲਿੱਕ-ਸੀਲੈਕਟ ਕੈਪਚਾ ਜਨਰੇਸ਼ਨ ਅਤੇ ਵੈਰੀਫਿਕੇਸ਼ਨ ਲਾਇਬ੍ਰੇਰੀ, ਜੋ Native, Wasm, Wasm-GC ਅਤੇ JS ਟਾਰਗੇਟਾਂ ਨੂੰ ਵੀ ਸਪੋਰਟ ਕਰਦੀ ਹੈ।

ਚੈਲੈਂਜ ਇਮੇਜ ਨੂੰ ਡਾਇਨਾਮਿਕ WebP ਐਨੀਮੇਸ਼ਨ ਵਜੋਂ ਰੈਂਡਰ ਕੀਤਾ ਜਾਂਦਾ ਹੈ; ਅੰਦਰੂਨੀ ਤੌਰ ’ਤੇ ਇਹ [webp](https://github.com/anydb-run/api/tree/main/webp) ’ਤੇ ਨਿਰਭਰ ਕਰਕੇ ਲੌਸੀ ਐਨੀਮੇਸ਼ਨ ਐਨਕੋਡਿੰਗ ਕਰਦੀ ਹੈ, ਅਤੇ [blake3](https://github.com/anydb-run/api/tree/main/blake3) ਰਾਹੀਂ ਨਿਰਧਾਰਤਕ ਕੀ-ਨਿਸ਼ਪਾਦਨ ਤੇ WyRand ਪੂਰਵ-ਯਾਦ੍ਰਿਚਛਿਕ ਸਟ੍ਰੀਮ ਰਾਹੀਂ ਇਹ ਯਕੀਨੀ ਬਣਾਉਂਦੀ ਹੈ ਕਿ ਸਟੇਟ-ਰਹਿਤ ਹਿੱਟ ਖੇਤਰ Rust ਕਾਰਜਾਨਵਯਨ ਦੇ ਹਰ ਕੋਆਰਡੀਨੇਟ ਨਾਲ ਮੇਲ ਖਾਂਦੇ ਹਨ।

## ਵਰਤੋਂ ਦੀ ਉਦਾਹਰਨ

`moon.pkg` ਵਿੱਚ ਇਸ ਨੂੰ ਸ਼ਾਮਲ ਕਰੋ:

```moonbit
import {
  "anydb/api/captcha",
}
```

ਕੈਪਚਾ ਜਨਰੇਟ ਕਰੋ, ਇੰਟਰੈਕਟਿਵ ਸੰਕੇਤ ਰੈਂਡਰ ਕਰੋ ਅਤੇ ਯੂਜ਼ਰ ਦੇ ਕਲਿੱਕ ਨੂੰ ਐਸਿੰਕ੍ਰੋਨਸ ਤੌਰ ’ਤੇ ਸਥਾਈ ਕਰਕੇ ਜਾਂਚੋ:

```moonbit
// ਬਿਨਾਂ I/O ਸ਼ੁੱਧ ਫੰਕਸ਼ਨ ਢੰਗ (ਉਨ੍ਹਾਂ ਸਥਿਤੀਆਂ ਲਈ ਢੁਕਵਾਂ ਜਿੱਥੇ ਹੋਸਟ ਐਸਿੰਕ੍ਰੋਨਸ ਸਟੋਰੇਜ ਖੁਦ ਨਿਯੰਤਰਿਤ ਕਰਦਾ ਹੈ)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// ਹੋਸਟ ਐਸਿੰਕ੍ਰੋਨਸ ਤੌਰ ’ਤੇ ਸਟੋਰੇਜ ਵਿੱਚ ਲਿਖਦਾ ਹੈ ਅਤੇ ਜਾਂਚ ਵੇਲੇ seed ਨੂੰ ਐਟਾਮਿਕ ਤੌਰ ’ਤੇ ਹਟਾਉਂਦਾ ਹੈ, ਫਿਰ ਕਲਿੱਕ ਕੋਆਰਡੀਨੇਟਾਂ ਦੀ ਪੁਸ਼ਟੀ ਕਰਦਾ ਹੈ
@captcha.verify_clicks(cfg, salt, seed, clicks)

// ਐਸਿੰਕ੍ਰੋਨਸ Store ਢੰਗ (ਕੋਰੂਟੀਨ ਸਸਪੈਂਸ਼ਨ ਰਾਹੀਂ ਬੈਕਐਂਡ ਸਟੋਰੇਜ ਨਾਲ ਜੁੜਨ ਦਾ ਸਮਰਥਨ)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// ਚੈਲੈਂਜ ਜਨਰੇਟ ਕਰੋ ਅਤੇ ਐਸਿੰਕ੍ਰੋਨਸ ਤੌਰ ’ਤੇ store ਵਿੱਚ ਲਿਖੋ (ttl_s~ ਸਕਿੰਟਾਂ ਦੀ ਸਮਾਪਤੀ ਮਿਆਦ ਨਾਲ)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips ਕ੍ਰਮਬੱਧ SVG ਸੰਕੇਤ ਗ੍ਰਾਫਿਕਸ ਹਨ, ਜਦਕਿ ch.rounds[0].webp ਡਾਇਨਾਮਿਕ WebP ਬਾਈਟਸਟ੍ਰੀਮ ਹੈ

// ਜਾਂਚ ਵੇਲੇ ਐਟਾਮਿਕ del(seed) ਖਪਤ ਟ੍ਰਿਗਰ ਹੁੰਦੀ ਹੈ ਅਤੇ ਪੁਸ਼ਟੀ ਤੋਂ ਬਾਅਦ seed ਰੱਦ ਕਰ ਦਿੱਤਾ ਜਾਂਦਾ ਹੈ
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

ਸੁਤੰਤਰ ਫੰਕਸ਼ਨਾਂ ਨਾਲ ਹਿੱਟ ਖੇਤਰ ਨਿਰਧਾਰਤ ਕਰੋ ਜਾਂ ਇੱਕ ਰਾਊਂਡ ਦਾ ਚੈਲੈਂਜ ਜਨਰੇਟ ਕਰੋ:

```moonbit
// ਕੇਵਲ ਜਾਂਚ ਪੁਆਇੰਟ ਨਿਰਧਾਰਤ ਕਰੋ, ਇਮੇਜ ਰੈਂਡਰਿੰਗ ਨਾ ਕਰੋ
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// ਨਿਰਧਾਰਤ ਰਾਊਂਡ ਦੇ ਇੰਟਰੈਕਟਿਵ ਗ੍ਰਾਫਿਕਸ ਅਤੇ ਡਾਇਨਾਮਿਕ WebP ਨੂੰ ਸੁਤੰਤਰ ਤੌਰ ’ਤੇ ਰੈਂਡਰ ਕਰੋ
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## ਇੰਟਰਫੇਸ ਵਿਵਰਣ

### ਐਸਿੰਕ੍ਰੋਨਸ ਸਟੋਰੇਜ ਕਰਾਰ

- `Store`: ਕੋਰੂਟੀਨ ਐਸਿੰਕ੍ਰੋਨਸ ਇੱਕ-ਬਾਰ ਚੈਲੈਂਜ ਸਥਿਤੀ ਸਟੋਰੇਜ ਦੀ ਵਿਸ਼ੇਸ਼ਤਾ, ਜਿਸ ਵਿੱਚ `async fn put(Self, Bytes, ttl_s~ : Int32)` (seed ਅਤੇ ਸਕਿੰਟ-ਪੱਧਰੀ ਸਮਾਪਤੀ ਮਿਆਦ ਲਿਖਣਾ) ਅਤੇ `async fn del(Self, Bytes) -> Bool` (ਐਟਾਮਿਕ ਤੌਰ ’ਤੇ ਹਟਾਉਣਾ ਅਤੇ seed ਦੇ ਵੈਧ ਹੋਣ ਬਾਰੇ ਵਾਪਸੀ) ਸ਼ਾਮਲ ਹਨ
- `MemStore(max_entries?, now_ms?)`: ਮੈਮੋਰੀ-ਮੈਪ ਕੀਤਾ `Store` ਸੰਦਰਭ ਕਾਰਜਾਨਵਯਨ, ਜੋ ਅਧਿਕਤਮ ਐਂਟਰੀ ਸੀਮਾ ਅਤੇ ਕਸਟਮ ਕਲਾਕ ਕਾਲਬੈਕ ਨੂੰ ਸਪੋਰਟ ਕਰਦਾ ਹੈ

### ਜਨਰੇਸ਼ਨ ਅਤੇ ਜਾਂਚ ਐਂਟਰੀ ਪੁਆਇੰਟ

- `Config` / `Config::default()`: ਕੈਨਵਸ ਦੀ ਚੌੜਾਈ-ਉਚਾਈ, ਐਨਕੋਡਿੰਗ ਗੁਣਵੱਤਾ, ਸਮਾਪਤੀ ਮਿਆਦ, ਰਾਊਂਡਾਂ ਦੀ ਗਿਣਤੀ ਅਤੇ ਹਿੱਟ ਸਹਿਣਸ਼ੀਲਤਾ ਕੌਂਫਿਗਰ ਕਰਦਾ ਹੈ
- `create_challenge(cfg, salt, seed)`: ਬਿਨਾਂ I/O ਸ਼ੁੱਧ ਫੰਕਸ਼ਨ, ਜੋ ਸਾਰੇ ਰਾਊਂਡਾਂ ਵਾਲਾ `Challenge` ਜਨਰੇਟ ਕਰਦਾ ਹੈ
- `verify_clicks(cfg, salt, seed, clicks)`: ਬਿਨਾਂ I/O ਸ਼ੁੱਧ ਫੰਕਸ਼ਨ, ਜੋ ਬਿਨਾਂ ਕਿਸੇ ਵਾਧੂ ਐਲੋਕੇਸ਼ਨ ਦੇ ਕਲਿੱਕ ਕੋਆਰਡੀਨੇਟਾਂ ਅਤੇ ਗੋਲ ਖੇਤਰ ਹਿੱਟ ਸਥਿਤੀ ਦੀ ਜਾਂਚ ਕਰਦਾ ਹੈ
- `Captcha(store, salt, config?)`: ਡਿਪਲਾਇਮੈਂਟ ਸਾਲਟ `salt`, ਵਿਕਲਪਿਕ `Config` ਅਤੇ ਸਟੋਰੇਜ ਬੈਕਐਂਡ ਨੂੰ ਬੰਨ੍ਹਦਾ ਹੈ ਅਤੇ ਪੈਰਾਮੀਟਰਾਂ ਦੀ ਜਾਂਚ ਕਰਦਾ ਹੈ
- `Captcha::create_with_seed(seed)`: ਐਸਿੰਕ੍ਰੋਨਸ ਤੌਰ ’ਤੇ `Challenge` ਜਨਰੇਟ ਕਰਦਾ ਹੈ ਅਤੇ `put(seed, ttl_s~)` ਰਾਹੀਂ ਇਸ ਨੂੰ `store` ਵਿੱਚ ਲਿਖਦਾ ਹੈ
- `Captcha::verify(seed, clicks)`: ਐਟਾਮਿਕ `del(seed)` ਖਪਤ ਕਾਲ ਟ੍ਰਿਗਰ ਕਰਦਾ ਹੈ ਅਤੇ ਕਲਿੱਕ ਕੋਆਰਡੀਨੇਟਾਂ ਦੀ ਜਾਂਚ ਕਰਦਾ ਹੈ
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: ਨਿਰਧਾਰਤਕ ਲੇਆਉਟ ਐਲਗੋਰਿਦਮ ਅਨੁਸਾਰ ਸਾਰੇ `Target` (ਕੇਂਦਰ ਅਤੇ ਹਿੱਟ ਰੇਡੀਅਸ) ਵਾਪਸ ਕਰਦਾ ਹੈ ਅਤੇ ਨਿਰਧਾਰਤ ਕਰਦਾ ਹੈ ਕਿ ਕੋਆਰਡੀਨੇਟ ਹਿੱਟ ਹੁੰਦਾ ਹੈ ਜਾਂ ਨਹੀਂ
- `generate_round(cfg, salt, seed, round_idx)`: ਇੱਕ ਰਾਊਂਡ ਦੀ `Round` ਇਮੇਜ ਅਤੇ SVG ਸੰਕੇਤ ਨੂੰ ਸੁਤੰਤਰ ਤੌਰ ’ਤੇ ਰੈਂਡਰ ਕਰਦਾ ਹੈ

### ਸਥਿਰਾਂਕ ਅਤੇ ਤਰੁੱਟੀਆਂ

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: ਸਾਲਟ ਲੰਬਾਈ, seed ਲੰਬਾਈ, ਡਿਫਾਲਟ ਸਮਾਪਤੀ ਮਿਆਦ, ਡਿਫਾਲਟ ਅਧਿਕਤਮ ਕੈਸ਼ ਕੀਤੇ seedਾਂ ਦੀ ਗਿਣਤੀ ਅਤੇ ਅਧਿਕਤਮ ਰਾਊਂਡ ਸੀਮਾ
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`; `message()` ਮੈਥਡ ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ

## ਆਰਕੀਟੈਕਚਰ ਡਿਜ਼ਾਈਨ

- ਨਿਰਧਾਰਤਕ ਕ੍ਰਿਪਟੋਗ੍ਰਾਫਿਕ ਨਿਸ਼ਪਾਦਨ: [blake3](https://github.com/anydb-run/api/tree/main/blake3) ਦੇ `hash_uint64_block` ਦੀ ਵਰਤੋਂ ਕਰਕੇ ਸਕੇਲਰ ਰਜਿਸਟਰਾਂ ਵਿੱਚ ਬਿਨਾਂ ਐਲੋਕੇਸ਼ਨ ਦੇ seed ਨਿਸ਼ਪਾਦਿਤ ਕੀਤਾ ਜਾਂਦਾ ਹੈ; `WyRand` ਨਾਲ ਮਿਲ ਕੇ ਵੱਖ-ਵੱਖ ਬੈਕਐਂਡਾਂ ’ਤੇ ਹਿੱਟ ਕੋਆਰਡੀਨੇਟਾਂ ਦੀ ਇਕਸਾਰਤਾ ਯਕੀਨੀ ਬਣਾਉਂਦਾ ਹੈ
- ਸਕਾਈਲਾਈਟ ਪਿਛੋਕੜ ਅਤੇ ਪਾਰਟੀਕਲ ਬੈਚਿੰਗ: ਪਾਰਟੀਕਲ ਵੰਡ ਲਈ ਸਟਰਕਚਰ-ਐਰੇ ਰਾਹੀਂ ਸਾਈਨ ਅਤੇ ਕੋਸਾਈਨ ਫੇਜ਼ ਘਟਕਾਂ ਨੂੰ ਪਹਿਲਾਂ ਤੋਂ ਗਣਨਾ ਕੀਤਾ ਜਾਂਦਾ ਹੈ। Native ਬੈਕਐਂਡ C/SIMD ਵਿਸਤਾਰਾਂ ਰਾਹੀਂ ARM64 NEON ਅਤੇ x86_64 AVX2 ’ਤੇ ਸਕਾਈਲਾਈਟ ਡ੍ਰਾਇੰਗ ਅਤੇ ਬਿਨਾਂ ਬ੍ਰਾਂਚ ਵਾਲੇ ਪ੍ਰਕਾਸ਼-ਧੱਬਿਆਂ ਦੀ ਐਲੀਆਸਿੰਗ ਨੂੰ ਤੇਜ਼ ਕਰਦਾ ਹੈ; ਬਾਕੀ ਬੈਕਐਂਡ ਸਕੇਲਰ ਜਾਂ SWAR ਪਥ ਚਲਾਉਂਦੇ ਹਨ ਅਤੇ ਐਨਵਲਪ ਬਾਕਸਾਂ ਰਾਹੀਂ ਅਦਿਸ਼ਯ ਖੇਤਰਾਂ ਨੂੰ ਹਟਾਉਂਦੇ ਹਨ

## ਪ੍ਰਦਰਸ਼ਨ ਮੁਲਾਂਕਣ

${ ./bench.md }

ਬੈਂਚਮਾਰਕ ਪ੍ਰੋਗਰਾਮ ਅਤੇ ਸਮਾਂ-ਵਿਸ਼ਲੇਸ਼ਣ ਕੌਂਫਿਗਰੇਸ਼ਨ ਲਈ [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench) ਵੇਖੋ।
