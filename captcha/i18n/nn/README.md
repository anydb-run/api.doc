# captcha

Eit bibliotek for generering og validering av CAPTCHA med lysstrålepartiklar ved klikk, som støttar måla Native, Wasm, Wasm-GC og JS.

Utfordringsbiletet blir rendra som ein dynamisk WebP-animasjon. Internt brukar det [webp](https://github.com/anydb-run/api/tree/main/webp) for tapsfull animasjonskoding, og sikrar via [blake3](https://github.com/anydb-run/api/tree/main/blake3) deterministisk nøkkelutleiing og WyRand sin pseudotilfeldige straum at dei tilstandsfråe treffområda er koordinatkonsistente med Rust-implementasjonen.

## Brukarexempel

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

Generer CAPTCHA, render interaktive tips og lagre samt valider brukarklikk asynkront:

```moonbit
// Rein funksjonsmåte utan I/O (eigna når vertsmiljøet styrer asynkron lagring sjølv)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Vertsmiljøet skriv asynkront til lagringa, slettar seed atomært ved validering og samanliknar deretter klikkkoordinatane
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Asynkron Store-måte (støttar coroutine-suspensjon for kopling til backend-lagring)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Generer ei utfordring og skriv ho asynkront til store (med ttl_s~ sekund som utløpstid)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips innehald dei ordna SVG-tipsfigurane, medan ch.rounds[0].webp er den dynamiske WebP-bytestraumen

// Ved validering utløyser ein atomær del(seed)-operasjon forbruk; etter godkjenning blir seeden ugyldiggjord
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Bruk separate funksjonar til å utleie treffområdet eller generere ei enkelt runde:

```moonbit
// Utreknar berre valideringspunkta utan å rendere biletet
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Renderer interaktive figurar og dynamisk WebP for ei bestemt runde separat
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Grensesnittoversikt

### Kontrakt for asynkron lagring

- `Store`: Eit kjenneteikn for asynkron lagring av tilstanden til éin utfordring i ein coroutine, som inneheld `async fn put(Self, Bytes, ttl_s~ : Int32)` (skriv inn seed og sekundbasaert utløpstid) og `async fn del(Self, Bytes) -> Bool` (atomær sletting og returnerer om seeden var gyldig)
- `MemStore(max_entries?, now_ms?)`: Ei referanseimplementasjon av `Store` i minnet, som støttar øvre grense for talet på postar og tilpassa klokke-callback

### Inngangspunkt for generering og validering

- `Config` / `Config::default()`: Konfigurerer breidd og høgd på lerretet, kodingskvalitet, utløpstid, tal på rundar og trefftoleranse
- `create_challenge(cfg, salt, seed)`: Rein funksjon utan I/O som genererer ein `Challenge` som inneheld alle rundene
- `verify_clicks(cfg, salt, seed, clicks)`: Rein funksjon utan I/O som validerer klikkkoordinatar og sirkelområde-treffstatus utan noka ekstra allokering
- `Captcha(store, salt, config?)`: Bindi distribusjonssaltet `salt`, valfri `Config` og lagringsbackend, og validerer parametrane
- `Captcha::create_with_seed(seed)`: Genererer asynkront ein `Challenge` og skriv han til `store` via `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: Utløyser eit atomært `del(seed)`-forbruk og validerer klikkkoordinatane
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: Returnerer alle `Target`-objekta (senter og treffradius) basert på ein deterministisk oppsettsalgoritme og avgjer om koordinaten treffer
- `generate_round(cfg, salt, seed, round_idx)`: Renderer separat biletet og SVG-tipsa for éin `Round`

### Konstantar og feil

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: Avgrensingar for salt, seed, standard utløpstid, standard maks tal på lagra seed og maks tal på rundar
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`, med metoden `message()`

## Arkitekturdesign

- Deterministisk kryptografisk nøkkelutleiing: Bruk `hash_uint64_block` i [blake3](https://github.com/anydb-run/api/tree/main/blake3) til å utleie seed utan allokering i skalarregister, i kombinasjon med `WyRand` for å sikre konsistente treffkoordinatar på tvers av backendar
- Bakgrunnslys og partikkelbatching: Partikkelfordelinga nyttar eit strukturarray med førehandsrekna sinus- og cosinusfaseledd. Native-backendar nyttar C/SIMD-utvidingar for å akselerere teikning av himmellys og forgreiningsfri lysflekk-antialiasing med ARM64 NEON og x86_64 AVX2, medan øvrigje backendar køyrer skalarar eller SWAR-sveisar og filtrerer bort usynlege område med omslutningsboksar

## Prestasjonsmåling

${ ./bench.md }

Konfigurasjon for benchmarkprogrammet og tidsanalyse finn du i [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
