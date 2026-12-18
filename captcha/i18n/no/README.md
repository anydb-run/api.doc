# captcha

Library for generering og verifisering av CAPTCHA med lyspartikkel-klikkvalg, med støtte for Native, Wasm, Wasm-GC og JS som målplattform.

Utfordringsbildet gjengis som en dynamisk WebP-animasjon. Internt avhenger det av [webp](https://github.com/anydb-run/api/tree/main/webp) for tapfull animasjonskoding, og benytter [blake3](https://github.com/anydb-run/api/tree/main/blake3) for deterministisk nøkkelutledning og WyRand-pseudotilfeldig strøm for å sikre at de tilstandsfridde treffområdene samsvarer koordinat for koordinat med Rust-implementasjonen.

## Bruksempel

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

Generer CAPTCHA, gjengiv interaktive veiledninger, og lagre asynkront samt validere brukerklikk:

```moonbit
// Ren funksjon uten I/O (egnet når verten selv styrer asynkron lagring)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Verten skriver asynkront til lagringen, sletter seed atomært under validering og sjekker deretter klikkkoordinatene
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Asynkron Store-metode (støtter korutinesuspensjon for tilkobling til backend-lagring)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Generer utfordring og skriv den asynkront til store (med ttl_s~ sekunder som utløpstid)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips inneholder ordnede SVG-veiledningsfigurer, ch.rounds[0].webp er den dynamiske WebP-bytestrømmen

// Validering utløser atomær forbruk av del(seed), og seed revokes etter godkjennelse
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Bruk separate funksjoner for å utlede treffområder eller generere én rundes utfordring:

```moonbit
// Utleder bare valideringspunktene uten å utføre bildgjengivelse
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Gjengir separat de interaktive figurene og den dynamiske WebP-en for en bestemt runde
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Grensesnittsdokumentasjon

### Kontrakt for asynkron lagring

- `Store`: Et kjennetegn for asynkron engangsbruke av utfordringsstatus i korutiner, med `async fn put(Self, Bytes, ttl_s~ : Int32)` (skriver inn seed og utløpstid i sekunder) og `async fn del(Self, Bytes) -> Bool` (atomær sletting som returnerer om seed var gyldig)
- `MemStore(max_entries?, now_ms?)`: Minnekoblet referanseimplementasjon av `Store`, støtter maksimalt antall poster og tilpasset klokke-callback

### Inngangspunkter for generering og validering

- `Config` / `Config::default()`: Konfigurerer lerrets bredde og høyde, kodingskvalitet, utløpstid, antall runder og trefftoleranse
- `create_challenge(cfg, salt, seed)`: Ren funksjon uten I/O, genererer en `Challenge` som inneholder alle runder
- `verify_clicks(cfg, salt, seed, clicks)`: Ren funksjon uten I/O, validerer klikkkoordinater og treffstatus i sirkelområder uten ekstra allokeringer
- `Captcha(store, salt, config?)`: Binder implementasjonssaltet `salt`, valgfri `Config` og lagringsbackend, og validerer parameterne
- `Captcha::create_with_seed(seed)`: Genererer asynkront en `Challenge` og skriver den til `store` via `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: Utløser atomær `del(seed)`-forbruk og validerer klikkkoordinatene
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: Returnerer alle `Target`-objekter (senter og treffradius) basert på deterministisk oppstillingsalgoritme, og avgjør om koordinatene treffer
- `generate_round(cfg, salt, seed, round_idx)`: Gjengir separat én rundes `Round`-bile

### Konstanter og feil

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: Begrensninger for saltverdi, frø, standard levetid, standard maks antall lagrede frø og maks antall runder
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`, med metoden `message()`

## Arkitekturdesign

- Deterministisk kryptografisk utledning: Bruker `hash_uint64_block` fra [blake3](https://github.com/anydb-run/api/tree/main/blake3) for å utlede frø i skalarregisteret uten minnetildeling, kombinert med `WyRand` for å sikre konsistente treffkoordinater på tvers av backend-er
- Skylights-bakgrunn og batchbehandling av partikler: Partikkelfordelingen bruker et strukturarray med forhåndsutregnede sinus- og cosinusfasekomponenter. Native-backend-en akselererer skylights-tegning og forgreningsfri gjennomblanding av lysflekker via C/SIMD-utvidelser for ARM64 NEON og x86_64 AVX2. Andre backend-er kjører skalar- eller SWAR-stier og fjerner usynlige områder basert på innkapslingsbokser

## Ytelsesvurdering

${ ./bench.md }

Benchmarkprogrammer og konfigurasjon for tidsprofilering finnes i [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
