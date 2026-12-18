# captcha

'n Biblioteek vir die generering en verifikasie van ligstroom-deeltjieklik-veiligheidscodes, met ondersteuning vir Native, Wasm, Wasm-GC en JS-teikens.

Die uitdagingsbeeld word as 'n dinamiese WebP-animasie gerender. Intern word [webp](https://github.com/anydb-run/api/tree/main/webp) gebruik om verliesgewende animasiekodering te voltooi, terwyl [blake3](https://github.com/anydb-run/api/tree/main/blake3) se deterministiese sleutelafleiding en WyRand se pseudowillekeurige stroom verseker dat die toestandlose trefgebiede presies ooreenstem met dié van die Rust-implementering vir elke koördinaat.

## Gebruikvoorbeeld

Voer dit in `moon.pkg` in:

```moonbit
import {
  "anydb/api/captcha",
}
```

Genereer die veiligheidskode, render die interaktiewe wenke, en hou die gebruikersklik asynchronies volhoubaar en verifieer dit:

```moonbit
// 'n I/O-vrye suiwer-funksiemodus (geskik wanneer die gasheer self asynchrone berging beheer)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Die gasheer skryf asynchronies na die berging, verwyder die seed atomies tydens verifikasie, en bevestig dan die klikkoördinate
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Asynchrone Store-modus (ondersteun korutienonderbreking vir toegang tot agtergrondberging)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Genereer die uitdaging en skryf dit asynchronies na die store (met 'n ttl_s~-sekonde-veralmyd)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips bevat die geordende SVG-wenkgrafika, en ch.rounds[0].webp die dinamiese WebP-bystroom

// Tydens verifikasie word atomiese del(seed) verbruik geaktiveer; na verifikasie word die seed ingetrek
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Gebruik onafhanklike funksies om die trefgebied af te lei of 'n enkele rondte-uitdaging te genereer:

```moonbit
// Bereken slegs die verifikasiekoördinate; geen beeldrendering word uitgevoer nie
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Render die interaktiewe grafika en dinamiese WebP vir 'n spesifieke rondte onafhanklik
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Koppelvlakbeskrywing

### Asynchrone bergingskontrak

- `Store`: 'n korutien-gebaseerde asynchrone eendagse uitdagingsstate-bergingkenmerk, met `async fn put(Self, Bytes, ttl_s~ : Int32)` (skryf die seed en sy vervaltyd in sekondes) en `async fn del(Self, Bytes) -> Bool` (verwyder atomies en gee terug of die seed geldig was)
- `MemStore(max_entries?, now_ms?)`: 'n in-geheue-gemapte `Store`-verwysingsimplementering wat 'n maksimum aantal inskrywings en 'n pasgemaakte klokterugroep ondersteun

### Ingangspunte vir generering en verifikasie

- `Config` / `Config::default()`: Konfigureer die doek se breedte en hoogte, kodeerkwaliteit, vervaltyd, aantal rondtes en treftoleransie
- `create_challenge(cfg, salt, seed)`: 'n I/O-vrye suiwer funksie wat 'n `Challenge` met alle rondtes genereer
- `verify_clicks(cfg, salt, seed, clicks)`: 'n I/O-vrye suiwer funksie wat klikkoördinate en sirkelgebied-trefstatus verifieer sonder bykomende geheugentoewysing
- `Captcha(store, salt, config?)`: Bind die implementeringssout `salt`, 'n opsionele `Config` en die bergingsagtergrond, en verifieer die parameters
- `Captcha::create_with_seed(seed)`: Genereer asynchronies 'n `Challenge` en skryf dit via `put(seed, ttl_s~)` na die `store`
- `Captcha::verify(seed, clicks)`: Aktiveer 'n atomiese `del(seed)`-verbruikaanroep en verifieer die klikkoördinate
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: Gee volgens 'n deterministiese uitlegalgoritme alle `Target`-objekte (sentrums en trefradiusse) terug en bepaal of 'n koördinaat binne 'n trefgebied val
- `generate_round(cfg, salt, seed, round_idx)`: Render die beeld en SVG-wenke vir 'n enkele `Round` onafhanklik

### Konstantes en foute

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: Beperkings vir soutlengte, seedlengte, standaardvervaltyd, maksimum aantal geborgde seeds en maksimum aantal rondtes
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`, met 'n `message()`-metode

## Argitektuurontwerp

- Deterministiese kriptografiese afleiding: Gebruik [blake3](https://github.com/anydb-run/api/tree/main/blake3) se `hash_uint64_block` om seeds sonder geheugentoewysing in skalêre registre af te lei, en kombineer dit met `WyRand` om koördinaatkonsekwentheid tussen agtergronde te verseker
- Heldere agtergrond en deeltjies-batchverwerking: Die deeltjieverdeling gebruik 'n struktuur-lis wat vooraf bereken is vir sinus- en kosinusfasekomponente. Die Native-agtergrond versnel die helder agtergrondtekening en vertakkingsvrye ligkol-artefakte met C/SIMD-uitbreidings vir ARM64 NEON en x86_64 AVX2; die ander agtergronde gebruik skalêre of SWAR-paaie en skiet onsigbare gebiede uit volgens hul omhullende kassies

## Prestasie-evaluering

${ ./bench.md }

Die konfigurasie vir die maatstafprogram en tydanalise is beskikbaar by [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
