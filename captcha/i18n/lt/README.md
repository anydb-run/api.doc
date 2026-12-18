# captcha

„Liuguang" dalelių paspaudimų CAPTCHA generavimo ir patikros biblioteka, palaikanti Native, Wasm, Wasm-GC ir JS taikinius.

Iššūkio vaizdas atvaizduojamas kaip dinaminė WebP animacija. Vidinėse sistemose naudojamas [webp](https://github.com/anydb-run/api/tree/main/webp) nuostolingam animacijos kodavimui, o [blake3](https://github.com/anydb-run/api/tree/main/blake3) deterministinis raktų išvedimas ir WyRand pseudosutiktas atsitiktinių skaičių srautas užtikrina, kad be būsenos pataikymo sritys ir Rust įgyvendinimo koordinatės būtų vienodos kiekvieno taško lygmeniu.

## Naudojimo pavyzdys

Įtraukite į `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

Sugeneruokite CAPTCHA, atvaizduokite interaktyvius patarimus ir asinchroniškai išsaugokite bei patikrinkite naudotojo paspaudimus:

```moonbit
// Be I/O veikianti grynoji funkcija (tinka scenarijams, kai šeimininkas pats valdo asinchroninį saugojimą)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Šeimininkas asinchroniškai įrašo į saugyklą, patikros metu atomiškai ištrina seed ir tada patikrina paspaudimo koordinates
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Asinchroninio Store būdas (palaiko korutinų sustabdymą prijungus prie galinės saugyklos)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Sugeneruokite iššūkį ir asinchroniškai įrašykite į store (su ttl_s~ sekundžių galiojimo laiku)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips – tvarkingas SVG patarimų vaizdas, ch.rounds[0].webp – dinaminio WebP baitų srautas

// Patikros metu suaktyvinamas atomiškas del(seed) sunaudojimas, patikrinus seed atšaukiamas
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Naudokite atskiras funkcijas pataikymo sričiai nustatyti arba vieno rato iššūkiui sugeneruoti:

```moonbit
// Nustatykite tik patikros taškus, neatvaizduodami vaizdo
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Atskirai atvaizduokite nurodyto rato interaktyvius grafikus ir dinaminį WebP
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Sąsajos aprašymas

### Asinchroninio saugojimo sutartis

- `Store`: korutinoms skirta asinchroninė vienkartinio iššūkio būsenos saugojimo sąsaja, apimanti `async fn put(Self, Bytes, ttl_s~ : Int32)` (įrašo seed ir galiojimo laiką sekundėmis) ir `async fn del(Self, Bytes) -> Bool` (atominiu būdu ištrina ir grąžina, ar seed buvo galiojantis)
- `MemStore(max_entries?, now_ms?)`: atminties žemėlapio `Store` etaloninė įgyvendinimas, palaikanti didžiausią įrašų skaičių ir pasirinktinį laikrodžio skambučio funkciją

### Generavimo ir patikros įėjimai

- `Config` / `Config::default()`: konfigūruoja drobės plotį ir aukštį, kodavimo kokybę, galiojimo laiką, ratų skaičių bei pataikymo toleranciją
- `create_challenge(cfg, salt, seed)`: be I/O veikianti grynoji funkcija, sugeneruojanti visus ratus apimantį `Challenge`
- `verify_clicks(cfg, salt, seed, clicks)`: be I/O veikianti grynoji funkcija, be papildomo atminties skirstymo patikrinanti paspaudimų koordinates ir pataikymą į apskritimo sritis
- `Captcha(store, salt, config?)`: susieja diegimo druską `salt`, neprivalomą konfigūraciją `Config` ir saugyklos galinę dalį bei patikrina parametrus
- `Captcha::create_with_seed(seed)`: asinchroniškai sugeneruoja `Challenge` ir įrašo jį į `store` per `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: suaktyvina atomišką `del(seed)` sunaudojimo kvietimą ir patikrina paspaudimo koordinates
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: pagal deterministinį išdėstymo algoritmą grąžina visus `Target` (centrus ir pataikymo spindulius) bei patikrina, ar koordinatos patenka į sritį
- `generate_round(cfg, salt, seed, round_idx)`: atskirai atvaizduoja vieno rato `Round` vaizdą ir SVG patarimus

### Konstantos ir klaidos

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: druskos ir seed ilgiai, numatytasis galiojimo laikas, numatytasis didžiausias išsaugomų seed skaičius bei didžiausio ratų skaičiaus apribojimas
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`; suteikia `message()` metodą

## Architektūros projektavimas

- Deterministinis kriptografinis išvedimas: naudojant [blake3](https://github.com/anydb-run/api/tree/main/blake3) `hash_uint64_block` seed išvedamas skaliariniuose registruose be atminties skirstymo, o kartu su `WyRand` užtikrinamas vienodas pataikymo koordinatų rezultatas skirtingose galinėse sistemose
- Dienos šviesos fonas ir dalelių partinis apdorojimas: dalelių pasiskirstymui iš anksto apskaičiuojamos struktūrų masyvo sinusų ir kosinusų fazės komponentės. Native galinėje sistemoje C/SIMD plėtiniai spartina ARM64 NEON ir x86_64 AVX2 dienų šviesos piešimą bei šviesos dėmių bešakojį susimaišymą, o kitose galinėse sistemose vykdomi skaliariniai arba SWAR keliai ir pagal apimties dėžes atmetami nematomi plotai

## Našumo vertinimas

${ ./bench.md }

Etalono programų ir laiko analizės konfigūracija pateikta [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
