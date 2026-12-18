# captcha

Knižnica na generovanie a overovanie captcha pomocou interaktívneho výberu svetelných častíc, ktorá podporuje ciele Native, Wasm, Wasm-GC aj JS.

Obrázok výzvy sa vykresľuje ako dynamická animácia vo formáte WebP. Interná implementácia využíva [webp](https://github.com/anydb-run/api/tree/main/webp) na komprimované kódovanie animácie a prostredníctvom deterministického odvodenia kľúča pomocou [blake3](https://github.com/anydb-run/api/tree/main/blake3) a pseudonáhodného toku WyRand zaručuje zhodu oblastí zásahov bez stavu s implementáciou v Ruste na úrovni jednotlivých súradníc.

## Príklad použitia

Do `moon.pkg` pridajte:

```moonbit
import {
  "anydb/api/captcha",
}
```

Vygenerujte captcha, vykreslite interaktívne pokyny, asynchrónne ich trvalo uložte a overte kliknutie používateľa:

```moonbit
// Čistá funkcia bez I/O (vhodná, keď hostiteľ sám riadi asynchrónne ukladanie)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Hostiteľ asynchrónne zapíše do úložiska, pri overovaní atomárne odstráni seed a následne skontroluje súradnice kliknutia
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Asynchrónny spôsob s úložiskom (podporuje pozastavenie korutín a pripojenie k backendovému úložisku)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Vygenerujte výzvu a asynchrónne ju zapíšte do úložiska (s časom vypršania ttl_s~ sekundy)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips obsahuje usporiadané SVG grafické pokyny a ch.rounds[0].webp dynamický tok bajtov vo formáte WebP

// Overenie spustí atomárne spotrebovanie pomocou del(seed) a po úspešnom overení seed zneplatní
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Pomocou samostatných funkcií odvoďte oblasti zásahov alebo vygenerujte jednu výzvu:

```moonbit
// Iba odvodí overovacie body, bez vykresľovania obrázka
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Samostatne vykreslí interaktívne prvky a dynamický WebP pre určené kolo
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Popis rozhraní

### Zmluva asynchrónneho úložiska

- `Store`: charakteristika asynchrónneho ukladania stavu jednorazovej výzvy pomocou korutín, zahŕňa `async fn put(Self, Bytes, ttl_s~ : Int32)` (zapíše seed a čas vypršania v sekundách) a `async fn del(Self, Bytes) -> Bool` (atomárne odstráni a vráti, či bol seed platný)
- `MemStore(max_entries?, now_ms?)`: referenčná implementácia `Store` mapovaná v pamäti, ktorá podporuje maximálny počet položiek a vlastný callback pre aktuálny čas

### Vstupné body pre generovanie a overovanie

- `Config` / `Config::default()`: konfigurácia šírky a výšky plátna, kvality kódovania, času vypršania, počtu kôl a tolerancie zásahu
- `create_challenge(cfg, salt, seed)`: čistá funkcia bez I/O, ktorá vygeneruje `Challenge` obsahujúce všetky kolá
- `verify_clicks(cfg, salt, seed, clicks)`: čistá funkcia bez I/O, ktorá bez dodatočnej alokácie overí súradnice kliknutí a stav zásahu do kruhových oblastí
- `Captcha(store, salt, config?)`: viaže implementáciu k nasadenej soli `salt`, voliteľnej konfigurácii `Config` a backendu úložiska a overí parametre
- `Captcha::create_with_seed(seed)`: asynchrónne vygeneruje `Challenge` a zapíše ju do `store` pomocou `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: spustí atomárne spotrebovanie pomocou `del(seed)` a overí súradnice kliknutí
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: podľa deterministického algoritmu rozloženia vráti všetky `Target` (stredy a polomery zásahu) a určí, či daná súradnica spadá do zásahovej oblasti
- `generate_round(cfg, salt, seed, round_idx)`: samostatne vykreslí obrázok a SVG pokyny pre jedno kolo `Round`

### Konštanty a chyby

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: dĺžka soli, dĺžka seedu, predvolený čas platnosti, predvolený maximálny počet ukladaných seedov a obmedzenie maximálneho počtu kôl
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`; poskytuje metódu `message()`

## Návrh architektúry

- Deterministické kryptografické odvodenie: pomocou `hash_uint64_block` z [blake3](https://github.com/anydb-run/api/tree/main/blake3) sa v skalárnych registroch bez alokácie odvodzuje seed a spolu s `WyRand` sa zaručuje zhoda súradníc zásahov naprieč backendmi
- Pozadie s mimoriadnym osvetlením a dávkové spracovanie častíc: rozloženie častíc využíva vopred vypočítané zložky sínusoidy a kosínusoidy vo formáte poľa štruktúr. Backend Native prostredníctvom rozšírení C/SIMD zrýchľuje vykresľovanie mimoriadneho osvetlenia a bezvetvové prekrývanie svetelných škvŕn pomocou ARM64 NEON a x86_64 AVX2; ostatné backendy používajú skalárne alebo SWAR cesty a podľa ohraničujúceho obdĺžnika odstraňujú neviditeľné oblasti

## Hodnotenie výkonu

${ ./bench.md }

Konfiguráciu referenčného programu a analýzy časovej náročnosti nájdete v [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
