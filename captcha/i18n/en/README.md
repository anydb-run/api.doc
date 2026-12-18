# captcha

A particle-based click-to-verify captcha generation and validation library, supporting Native, Wasm, Wasm-GC, and JS targets.

The challenge image is rendered as a dynamic WebP animation, relying internally on [webp](https://github.com/anydb-run/api/tree/main/webp) for lossy animation encoding, and using [blake3](https://github.com/anydb-run/api/tree/main/blake3) deterministic key derivation together with the WyRand pseudo-random stream to ensure stateless hit regions match the Rust implementation coordinate by coordinate.

## Usage Example

Import in `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

Generate a CAPTCHA, render interactive prompts, and asynchronously persist and verify user clicks:

```moonbit
// Pure-function approach without I/O (suitable when the host manages async storage on its own)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// The host writes to storage asynchronously and atomically deletes the seed during verification, then checks the click coordinates
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Async Store approach (supports coroutine suspension to access backend storage)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Generate the challenge and write to the store asynchronously (with a second-level expiry via ttl_s~)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips contains ordered SVG hint graphics, and ch.rounds[0].webp contains an animated WebP byte stream

// Trigger an atomic del(seed) consumption during verification; revoke the seed after validation
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Use standalone functions to derive hit regions or generate a single-round challenge:

```moonbit
// Derive only the verification points without executing image rendering
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Independently render the interactive graphics and animated WebP for a specified round
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## API Reference

### Async Storage Contract

- `Store`: a coroutine-async one-shot challenge state storage trait, including `async fn put(Self, Bytes, ttl_s~ : Int32)` (writes the seed with a second-level expiry) and `async fn del(Self, Bytes) -> Bool` (atomically deletes and returns whether the seed was valid)
- `MemStore(max_entries?, now_ms?)`: an in-memory `Store` reference implementation, supporting a maximum entry limit and a custom clock callback

### Generation and Verification Entry Points

- `Config` / `Config::default()`: configure canvas width and height, encoding quality, expiry, round count, and hit tolerance
- `create_challenge(cfg, salt, seed)`: A pure function with no I/O, generating a `Challenge` containing all rounds
- `verify_clicks(cfg, salt, seed, clicks)`: A pure function with no I/O, verifying click coordinates and circular-region hit states with zero additional allocations
- `Captcha(store, salt, config?)`: Binds the deployment salt `salt`, optional `Config`, and storage backend, and validates parameters
- `Captcha::create_with_seed(seed)`: Asynchronously generates a `Challenge` and writes it to `store` via `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: Triggers an atomic `del(seed)` consumption call and verifies click coordinates
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: returns all `Target`s (center and hit radius) via a deterministic layout algorithm and tests whether a coordinate is a hit
- `generate_round(cfg, salt, seed, round_idx)`: independently renders a single-round `Round` image and SVG hint

### Constants and Errors

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: salt length, seed length, default TTL, default max cached seeds, and max round constraints
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`, with a `message()` method

## Architecture

- Deterministic cryptographic key derivation: uses [blake3](https://github.com/anydb-run/api/tree/main/blake3)'s `hash_uint64_block` to derive seeds with zero allocation in scalar registers, combined with `WyRand` to ensure consistent hit coordinates across backends
- Daylight background and particle batch processing: particle distributions use struct-of-arrays to precompute sine/cosine phase components; the Native backend accelerates ARM64 NEON and x86_64 AVX2 daylight rendering and branchless light-spot blending via C/SIMD extensions, while other backends run scalar or SWAR paths and cull invisible regions using bounding boxes

## Performance Benchmarks

${ ./bench.md }

See [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench) for the benchmark program and profiling configuration.
