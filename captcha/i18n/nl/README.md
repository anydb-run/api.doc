# captcha

Bibliotheek voor het genereren en valideren van captcha's met lichtdeeltjes, met ondersteuning voor Native, Wasm, Wasm-GC en JS als doelen.

De uitdaging wordt gerenderd als een dynamische WebP-animatie. Intern wordt [webp](https://github.com/anydb-run/api/tree/main/webp) gebruikt voor lossy animatiecodering, terwijl [blake3](https://github.com/anydb-run/api/tree/main/blake3) voor deterministische sleutelafleiding en WyRand voor een pseudowillekeurige stroom zorgen dat de stateless raakvlakken per coördinaat identiek zijn aan de Rust-implementatie.

## Gebruiksvoorbeeld

Importeer in `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

Genereer een captcha, render interactieve hints en sla asynchroon op en valideer de klikken van de gebruiker:

```moonbit
// Zuivere functie zonder I/O (geschikt wanneer de host zelf de asynchrone opslag regelt)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// De host schrijft asynchroon naar de opslag, verwijdert de seed atomair tijdens de validatie en controleert de klikcoördinaten
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Asynchrone Store-aanpak (ondersteunt het pauzeren van coroutines voor koppeling met een back-endopslag)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Genereer een uitdaging en schrijf deze asynchroon naar de store (met een TTL van ~ seconden)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips bevat de SVG-hints in de juiste volgorde; ch.rounds[0].webp bevat de dynamische WebP-byteflow

// Tijdens de validatie wordt de seed atomair via del(seed) verbruikt en na verificatie ingetrokken
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Gebruik afzonderlijke functies om de raakvlakken af te leiden of een enkele ronde te genereren:

```moonbit
// Alleen de validatiepunten afleiden, zonder beeldrendering uit te voeren
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Onafhankelijk de interactieve graphics en dynamische WebP van een specifieke ronde renderen
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Interfacebeschrijving

### Contract voor asynchrone opslag

- `Store`: kenmerk voor asynchrone eenmalige opslag van uitdagingstatus via coroutines, met `async fn put(Self, Bytes, ttl_s~ : Int32)` (schrijft de seed en de TTL in seconden) en `async fn del(Self, Bytes) -> Bool` (verwijdert atomair en geeft aan of de seed geldig was)
- `MemStore(max_entries?, now_ms?)`: referentie-implementatie van een `Store` met geheugenmapping, die een maximum aantal items en een aangepaste klok-callback ondersteunt

### Entrepunten voor genereren en valideren

- `Config` / `Config::default()`: configureert canvasbreedte en -hoogte, coderingskwaliteit, TTL, aantal rondes en raakvlak-tolerantie
- `create_challenge(cfg, salt, seed)`: zuivere functie zonder I/O die een `Challenge` met alle rondes genereert
- `verify_clicks(cfg, salt, seed, clicks)`: zuivere functie zonder I/O die zonder extra allocatie de klikcoördinaten en de raakstatus in cirkels valideert
- `Captcha(store, salt, config?)`: bindt de implementatiesalt `salt`, een optionele `Config` en een opslag-backend en valideert de parameters
- `Captcha::create_with_seed(seed)`: genereert asynchroon een `Challenge` en schrijft deze via `put(seed, ttl_s~)` naar `store`
- `Captcha::verify(seed, clicks)`: start een atomaire `del(seed)`-operatie en valideert de klikcoördinaten
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: retourneert alle `Target`-objecten (centra en raakstralen) volgens een deterministisch lay-outalgoritme en bepaalt of een coördinaat raakt
- `generate_round(cfg, salt, seed, round_idx)`: rendert onafhankelijk de afbeelding en SVG-hints van een enkele `Round`

### Constanten en fouten

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: beperkingen voor saltlengte, seedlengte, standaard-TTL, maximaal aantal opgeslagen seeds en maximaal aantal rondes
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`, met een `message()`-methode

## Architectuurontwerp

- Deterministische cryptografische sleutelafleiding: gebruik `hash_uint64_block` van [blake3](https://github.com/anydb-run/api/tree/main/blake3) om zonder extra allocatie seeds in scalaire registers af te leiden, gecombineerd met `WyRand` om per coördinaat identieke raakvlakken over back-ends te garanderen
- Omgevingslicht-achtergrond en batchverwerking van deeltjes: de deeltjesverdeling gebruikt een struct-array waarin sinus- en cosinuscomponenten van de fase vooraf zijn berekend; de Native-backend versnelt via C/SIMD-uitbreidingen de tekening van omgevingslicht en de takingsvrije lichtvlekken voor ARM64 NEON en x86_64 AVX2, terwijl de overige back-ends scalaire of SWAR-paden gebruiken en onzichtbare gebieden filteren op basis van omhullende rechthoeken

## Prestatie-evaluatie

${ ./bench.md }

Zie [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench) voor de benchmarkprogramma's en de configuratie voor de analyse van de uitvoeringstijd.
