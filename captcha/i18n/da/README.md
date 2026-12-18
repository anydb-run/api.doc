# captcha

Bibliotek til generering og validering af captcha'er med lysende partikler og klik, med understøttelse af Native, Wasm, Wasm-GC og JS som målplatforme.

Udfordringsbilledet renderes som en dynamisk WebP-animation. Internt benyttes [webp](https://github.com/anydb-run/api/tree/main/webp) til tabsgivende animationskodning, mens [blake3](https://github.com/anydb-run/api/tree/main/blake3) sikrer deterministisk nøgleafledning, og WyRands pseudotilfældige strøm garanterer, at de tilstandsfrie træfområder stemmer koordinat for koordinat overens med Rust-implementeringen.

## Brugseksempel

Indfør i `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

Generer captcha'en, render de interaktive vejledninger og persistér samt valider brugerens klik asynkront:

```moonbit
// Rengørende funktion uden I/O (velegnet, når værten selv styrer asynkron lagring)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Værten skriver asynkront til lageret, sletter seedet atomisk under valideringen og kontrollerer derefter klikkoordinaterne
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Asynkron Store-metode (understøtter coroutine-suspension og tilslutning til backend-lagring)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Generer udfordringen og skriv den asynkront til store (med en udløbstid på ttl_s~ sekunder)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips indeholder de ordnede SVG-vejledningsfigurer, og ch.rounds[0].webp indeholder den dynamiske WebP-bytestrøm

// Valideringen udløser en atomisk del(seed)-operation, der forbruger seedet, og annullerer det efter bekræftelse
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Brug separate funktioner til at udlede træfområderne eller generere en enkelt udfordringsrunde:

```moonbit
// Udled kun valideringspunkterne uden at renderere billedet
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Render separat de interaktive figurer og den dynamiske WebP for en bestemt runde
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Grænsefladebeskrivelse

### Asynkron lagerkontrakt

- `Store`: Karakteristika for coroutine-baseret, asynkron engangslagring af udfordringstilstande. Omfatter `async fn put(Self, Bytes, ttl_s~ : Int32)` (skriver seedet med en udløbstid i sekunder) og `async fn del(Self, Bytes) -> Bool` (sletter atomisk og returnerer, om seedet var gyldigt)
- `MemStore(max_entries?, now_ms?)`: Referenceimplementering af en hukommelsesbaseret `Store`, som understøtter en øvre grænse for antallet af poster og brugerdefinerede klokkecallbacks

### Indgangspunkter til generering og validering

- `Config` / `Config::default()`: Konfigurerer lærredets bredde og højde, kodningskvalitet, udløbstid, antal runder og tolerance for træf
- `create_challenge(cfg, salt, seed)`: Rengørende funktion uden I/O, som genererer en `Challenge` med alle runder
- `verify_clicks(cfg, salt, seed, clicks)`: Rengørende funktion uden I/O, som validerer klikkoordinater og træfstatus for cirkelområder uden yderligere allokering
- `Captcha(store, salt, config?)`: Binder implementeringssaltet `salt`, en valgfri `Config`-konfiguration og et lagerbackend samt validerer parametrene
- `Captcha::create_with_seed(seed)`: Genererer asynkront en `Challenge` og skriver den til `store` via `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: Udløser en atomisk `del(seed)`-operation og validerer klikkoordinaterne
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: Returnerer alle `Target`-objekter (centrum og træfferadius) baseret på en deterministisk layoutalgoritme og afgør, om en koordinat befinder sig inden for et træfområde
- `generate_round(cfg, salt, seed, round_idx)`: Renderer separat billedet og SVG-vejledningen for en enkelt runde

### Konstanter og fejl

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: Begrænsninger for saltlængde, seedlængde, standardudløbstid, standardmaksimalt antal cachelagrede seeds og maksimalt antal runder
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`. Tilbyder metoden `message()`

## Arkitekturdesign

- Deterministisk kryptografisk afledning: Brug [blake3](https://github.com/anydb-run/api/tree/main/blake3)'s `hash_uint64_block` til at aflede seeds i skalare registre uden allokering. Kombineret med `WyRand` sikres konsistente træfkoordinater på tværs af backends
- Himmelbelysning og partikelbatchbehandling: Partikelfordelingen bruger et strukturarray til forudberegnede sinus- og cosinusfaser. Native-backend'en accelererer tegningen af himmelbelysning og forgreningsfri lyspletantialiasing via C/SIMD-udvidelser til ARM64 NEON og x86_64 AVX2. De øvrige backends kører skalare eller SWAR-paths og udelader usynlige områder ved hjælp af omsluttende rektangler

## Ydeevneevaluering

${ ./bench.md }

Se [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench) for benchmarkprogrammer og konfigurationer til analyse af køretid.
