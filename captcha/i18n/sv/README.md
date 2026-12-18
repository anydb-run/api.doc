# captcha

Bibliotek för generering och validering av Captcha med ljuspartiklar vid klick, med stöd för Native, Wasm, Wasm-GC och JS som målplattformar.

Utmaningsbilden renderas som en dynamisk WebP-animation. Internt används [webp](https://github.com/anydb-run/api/tree/main/webp) för förlustbringande animationskodning, medan [blake3](https://github.com/anydb-run/api/tree/main/blake3) används för deterministisk nyckelutledning och WyRand för en pseudorandomström. Detta säkerställer att de tillståndslösa träffområdena blir identiska med Rust-implementationen för varje koordinat.

## Användningsexempel

Importera i `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

Generera Captcha, rendera interaktiva ledtrådar, spara asynkront och validera användarens klick:

```moonbit
// I/O-fri ren funktion (lämplig när värden hanterar asynkron lagring själv)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Värden skriver asynkront till lagringen, raderar seed atomärt vid validering och kontrollerar sedan klickkoordinaterna
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Asynkron Store-metod (stöder pausning av korutiner för anslutning till backend-lagring)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Generera utmaning och skriv asynkront till store (med ttl_s~ sekunders utgångstid)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips innehåller ordnade SVG-ledtrådar, ch.rounds[0].webp innehåller den dynamiska WebP-byteströmmen

// Vid validering utlöses en atomär del(seed)-åtgärd som förbrukar seedet, vilket sedan återkallas efter verifiering
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Använd separata funktioner för att härleda träffområden eller generera en enskild utmaningsrunda:

```moonbit
// Härleder endast valideringspunkter, utan att rendera bilder
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Renderar separat de interaktiva figurerna och den dynamiska WebP-animationen för en specifik runda
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Gränssnittsbeskrivning

### Asynkrona lagringskontrakt

- `Store`: Karakteristik för asynkron engångslagring av utmaningsstatus med korutiner, inklusive `async fn put(Self, Bytes, ttl_s~ : Int32)` (skriver seed och utgångstid i sekunder) och `async fn del(Self, Bytes) -> Bool` (raderar atomärt och returnerar om seedet var giltigt)
- `MemStore(max_entries?, now_ms?)`: Referensimplementation av en `Store` i minnesmappning, med stöd för maximalt antal poster och anpassad klocka via callback

### Ingångspunkter för generering och validering

- `Config` / `Config::default()`: Konfigurerar ritdukens bredd och höjd, kodningskvalitet, utgångstid, antal rundor och tolerans för träffar
- `create_challenge(cfg, salt, seed)`: I/O-fri ren funktion som genererar en `Challenge` med alla rundor
- `verify_clicks(cfg, salt, seed, clicks)`: I/O-fri ren funktion som validerar klickkoordinater och träffstatus för cirkulära områden utan extra allokering
- `Captcha(store, salt, config?)`: Binder implementeringssaltet `salt`, en valfri `Config` och en lagringsbackend samt validerar parametrar
- `Captcha::create_with_seed(seed)`: Genererar asynkront en `Challenge` och skriver den till `store` via `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: Utlöser en atomär `del(seed)`-åtgärd och validerar klickkoordinaterna
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: Returnerar alla `Target` (centrum och träffradie) enligt en deterministisk layoutalgoritm och avgör om en koordinat träffar
- `generate_round(cfg, salt, seed, round_idx)`: Renderar separat bilden för en enskild `Round` samt SVG-ledtrådar

### Konstanter och fel

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: Begränsningar för saltlängd, seedlängd, standardutgångstid, maximalt antal cachade seed och maximalt antal rundor
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`, med metoden `message()`

## Arkitekturdesign

- Deterministisk kryptografisk nyckelutledning: Använder [blake3](https://github.com/anydb-run/api/tree/main/blake3):s `hash_uint64_block` för att utan allokering härleda seed i skalära register, kombinerat med `WyRand` för att säkerställa identiska träffkoordinater över olika backends
- Ljusbakgrund och partikelbatchning: Partikelfördelningen använder en strukturarray med förberäknade sinus- och cosinusfaskomponenter. Native-backend accelererar ritning av ljusbakgrund och förgreningsfri ljusfläcksuperposition för ARM64 NEON och x86_64 AVX2 via C/SIMD-utvidgningar. Övriga backends kör skalära eller SWAR-vägar och filtrerar bort osynliga områden med hjälp av omkretsboxar

## Prestandatestning

${ ./bench.md }

Konfiguration för benchmarkprogram och tidsanalys finns i [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
