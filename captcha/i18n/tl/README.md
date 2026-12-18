# captcha

Isang library para sa pagbuo at pag-verify ng CAPTCHA gamit ang mga kumikinang na particle, na sumusuporta rin sa mga target na Native, Wasm, Wasm-GC, at JS.

Ang mga imahe para sa hamon ay nire-render bilang dinamikong WebP animation. Sa loob, ginagamit nito ang [webp](https://github.com/anydb-run/api/tree/main/webp) para sa lossy animation encoding, at sa pamamagitan ng deterministic key derivation ng [blake3](https://github.com/anydb-run/api/tree/main/blake3) at ng pseudo-random stream ng WyRand, tinitiyak nito na ang stateless hit regions ay pareho sa bawat coordinate sa implementasyong Rust.

## Halimbawa ng Paggamit

Idagdag sa `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

Buuin ang CAPTCHA, i-render ang mga interactive na pahiwatig, i-persist ito nang asynchronous, at i-verify ang pag-click ng user:

```moonbit
// Paraan ng pure function na walang I/O (angkop para sa mga sitwasyong ang host mismo ang kumokontrol sa asynchronous storage)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Isinusulat ng host ang data sa storage nang asynchronous, at sa oras ng pag-verify, atomikong binubura ang seed bago suriin ang mga coordinate ng pag-click
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Paraan ng asynchronous Store (sumusuporta sa pag-suspend ng coroutine para ikonekta sa backend storage)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Bumuo ng hamon at isulat ito nang asynchronous sa store (may ttl_s~ na expiration time sa antas ng segundo)
let ch = cap.create_with_seed(seed)
// Ang ch.rounds[0].tips ay isang nakaayos na SVG na graphic para sa pahiwatig, habang ang ch.rounds[0].webp ay isang dynamic na WebP byte stream

// Sa oras ng pag-verify, pinapagana ang atomikong del(seed) para maubos ito; pagkatapos ng validasyon, kinakansela ang seed
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Gamitin ang mga hiwalay na function para makuha ang hit region o bumuo ng isang round ng hamon:

```moonbit
// Kinukuha lamang ang mga verification point, nang hindi nire-render ang imahe
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Hiwalay na nire-render ang interactive na graphic at dynamic na WebP para sa isang partikular na round
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Mga Detalye ng Interface

### Kontrata para sa Asynchronous Storage

- `Store`: Isang feature para sa asynchronous, one-time na pag-iimbak ng estado ng hamon gamit ang coroutine. Kasama rito ang `async fn put(Self, Bytes, ttl_s~ : Int32)` (nagsusulat ng seed at expiration time sa antas ng segundo) at `async fn del(Self, Bytes) -> Bool` (atomikong binubura at nagbabalik kung valid pa ang seed).
- `MemStore(max_entries?, now_ms?)`: Isang reference implementation ng memory-mapped na `Store`, na sumusuporta sa maximum na bilang ng entry at custom na clock callback.

### Mga Entry Point para sa Pagbuo at Pag-verify

- `Config` / `Config::default()`: Nagko-configure ng lapad at taas ng canvas, kalidad ng encoding, expiration time, bilang ng mga round, at hit tolerance.
- `create_challenge(cfg, salt, seed)`: Isang pure function na walang I/O na bumubuo ng `Challenge` na naglalaman ng lahat ng round.
- `verify_clicks(cfg, salt, seed, clicks)`: Isang pure function na walang I/O na nag-verify sa mga coordinate ng pag-click at sa hit status ng mga bilog na area nang walang karagdagang allocation.
- `Captcha(store, salt, config?)`: Nagbubuklod ng deployment salt na `salt`, opsyonal na `Config`, at storage backend, at nag-verify sa mga parameter.
- `Captcha::create_with_seed(seed)`: Nang asynchronous na bumubuo ng `Challenge` at isinusulat ito sa `store` gamit ang `put(seed, ttl_s~)`.
- `Captcha::verify(seed, clicks)`: Nagti-trigger ng atomikong `del(seed)` para maubos ito at nag-verify sa mga coordinate ng pag-click.
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: Ayon sa deterministic layout algorithm, ibinabalik ang lahat ng `Target` (sentro at hit radius) at tinutukoy kung tumama ang isang coordinate.
- `generate_round(cfg, salt, seed, round_idx)`: Hiwalay na nire-render ang imahe at SVG na pahiwatig para sa isang `Round`.

### Mga Constant at Error

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: Mga limitasyon para sa salt, seed, default na expiration time, default na maximum na bilang ng naka-cache na seed, at maximum na bilang ng round.
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`, na may kasamang `message()` method.

## Disenyo ng Arkitektura

- Deterministic na cryptographic derivation: Ginagamit ang `hash_uint64_block` ng [blake3](https://github.com/anydb-run/api/tree/main/blake3) para mag-derive ng seed nang walang allocation sa loob ng scalar register, kasama ang WyRand para matiyak na pareho ang mga hit coordinate sa iba't ibang backend.
- Background na parang liwanag ng araw at batch processing ng mga particle: Ang distribusyon ng mga particle ay gumagamit ng precomputed na sine at cosine phase components sa isang struct array. Ang Native backend ay nagpapabilis sa pagguhit ng liwanag ng araw at branchless light-spot antialiasing para sa ARM64 NEON at x86_64 AVX2 gamit ang C/SIMD extensions; ang ibang mga backend ay nagpapatakbo ng scalar o SWAR paths at inaalis ang mga hindi nakikitang bahagi batay sa envelope box.

## Pagsusuri sa Performance

${ ./bench.md }

Para sa configuration ng benchmark program at pagsusuri sa oras, tingnan ang [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
