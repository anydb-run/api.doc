# captcha

Plūsmas daļiņu noklikšķināšanas CAPTCHA ģenerēšanas un verifikācijas bibliotēka, kas vienlaikus atbalsta Native, Wasm, Wasm-GC un JS mērķus.

Uzdevuma attēls tiek atveidots kā dinamiska WebP animācija; iekšēji izmantots [webp](https://github.com/anydb-run/api/tree/main/webp) zaudējošai animācijas kodēšanai, savukārt [blake3](https://github.com/anydb-run/api/tree/main/blake3) noteikta kriptogrāfiskā atslēgas izvede kopā ar WyRand pseidogadījuma plūsmu nodrošina, ka bezstāvokļa trāpījuma apgabals ir koordinātu līmenī identisks Rust implementācijai.

## Lietošanas piemērs

Ievietojiet `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

Ģenerējiet CAPTCHA, atveidojiet interaktīvos norādījumus un asinhroni saglabājiet un verificējiet lietotāja noklikšķinājumus:

```moonbit
// Bez I/O tīra funkcija (piemērota gadījumiem, kad saimniekprogramma pati kontrolē asinhrono glabāšanu)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Saimniekprogramma asinhroni pieraksta krātuvē, verifikācijas laikā atomāri izdzēš seed un pēc tam pārbauda noklikšķinājuma koordinātas
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Asinhronās Store metode (atbalsta korutīnu apturēšanu un pieslēgšanu backenda krātuvei)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Ģenerējiet uzdevumu un asinhroni pierakstiet to store (ar ttl_s~ sekunžu derīguma termiņu)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips ir sakārtota SVG norāžu grafika, bet ch.rounds[0].webp — dinamiska WebP baitu plūsma

// Verifikācijas laikā tiek izraisīta atomāra del(seed) patēriņa darbība; pēc veiksmīgas pārbaudes seed tiek anulēts
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Izmantojiet atsevišķas funkcijas, lai noteiktu trāpījuma apgabalu vai ģenerētu viena raunda uzdevumu:

```moonbit
// Noteikt tikai verifikācijas punktus, neveicot attēla atveidi
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Neatkarīgi renderēt norādītās kārtas interaktīvo grafiku un dinamisko WebP
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Saskarnes apraksts

### Asinhronās glabāšanas līgums

- `Store`: koretīnu asinhrona vienreizēja izaicinājuma stāvokļa glabāšanas funkcionalitāte, kas ietver `async fn put(Self, Bytes, ttl_s~ : Int32)` (sēklas un sekundēs izteikta derīguma termiņa ierakstīšana) un `async fn del(Self, Bytes) -> Bool` (atomāra dzēšana, atgriež, vai sēkla bija derīga)
- `MemStore(max_entries?, now_ms?)`: atmiņā izvietota `Store` referenču implementācija, kas atbalsta maksimālo ierakstu skaita ierobežojumu un pielāgotu laika atsauces funkciju

### Ģenerēšanas un validācijas sākumpunkti

- `Config` / `Config::default()`: konfigurē audekla platumu un augstumu, kodēšanas kvalitāti, derīguma termiņu, kārtu skaitu un trāpījuma toleranci
- `create_challenge(cfg, salt, seed)`: tīra funkcija bez I/O, kas ģenerē `Challenge` ar visām kārtām
- `verify_clicks(cfg, salt, seed, clicks)`: tīra funkcija bez I/O, kas bez papildu atmiņas piešķiršanas validē klikšķu koordinātas un apla laukuma trāpījuma statusu
- `Captcha(store, salt, config?)`: piesaista izvietojuma sāli `salt`, opcionālo konfigurāciju `Config` un glabāšanas aizmuguri, kā arī validē parametrus
- `Captcha::create_with_seed(seed)`: asinhroni ģenerē `Challenge` un ar `put(seed, ttl_s~)` ieraksta to `store`
- `Captcha::verify(seed, clicks)`: izraisa atomāru `del(seed)` patērēšanas izsaukumu un validē klikšķu koordinātas
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: saskaņā ar deterministisko izkārtojuma algoritmu atgriež visus `Target` (centrs un trāpījuma rādiuss) un nosaka, vai koordinātas trāpa mērķī
- `generate_round(cfg, salt, seed, round_idx)`: neatkarīgi renderē vienas kārtas `Round` attēlu un SVG norādes

### Konstantes un kļūdas

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: sāles garums, sēklas garums, noklusējuma derīguma termiņš, noklusējuma maksimālais kešēto sēklu skaits un maksimālā kārtu skaita ierobežojums
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`; nodrošina metodi `message()`

## Arhitektūras izstrāde

- Deterministiska kriptogrāfiskā atvasināšana: izmantojot [blake3](https://github.com/anydb-run/api/tree/main/blake3) funkciju `hash_uint64_block`, skalārajos reģistros bez atmiņas piešķiršanas tiek atvasināta sēkla; kombinācijā ar `WyRand` tas nodrošina trāpījuma koordinātu konsekvenci starp dažādām aizmugurēm
- Gaišuma fona un daļiņu partiju apstrāde: daļiņu izvietojumā tiek izmantots struktūru masīvs, kurā iepriekš aprēķināti sinusa un kosinusa fāzes komponenti. Native aizmugurē C/SIMD paplašinājumi paātrina ARM64 NEON un x86_64 AVX2 gaišuma fona zīmēšanu un bezzaru gaismas plankumu pārklāšanos; pārējās aizmugurēs tiek izpildīti skalārie vai SWAR ceļi, un ārpus ietverošā taisstūra redzamie lauki tiek atmetti

## Veiktspējas novērtējums

${ ./bench.md }

Standarta testu programmas un izpildlaika profila konfigurācija atrodama [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
