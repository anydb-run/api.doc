# captcha

Knihovna pro generování a ověřování CAPTCHA s interaktivními částicemi světelných stop, která současně podporuje cíle Native, Wasm, Wasm-GC a JS.

Obrázek výzvy je vykreslen jako dynamická WebP animace. Interně závisí na [webp](https://github.com/anydb-run/api/tree/main/webp) pro ztrátové kódování animace a prostřednictvím deterministického odvození klíče [blake3](https://github.com/anydb-run/api/tree/main/blake3) a pseudonáhodného toku WyRand zajišťuje, že bezstavové oblasti zásahu odpovídají souřadnici po souřadnici implementaci v Rustu.

## Příklady použití

Importujte do souboru `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

Vygenerujte CAPTCHA, vykreslete interaktivní nápovědy a asynchronně trvale uložte a ověřte kliknutí uživatele:

```moonbit
// Čistě funkční přístup bez I/O (vhodné pro scénáře, kdy host sám řídí asynchronní úložiště)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Host asynchronně zapíše do úložiště a při ověřování atomicky smaže seed, poté zkontroluje souřadnice kliknutí
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Asynchronní způsob pomocí Store (podporuje pozastavení korutin pro napojení na backendové úložiště)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Vygenerujte výzvu a asynchronně ji zapište do store (s expirací ttl_s~ v sekundách)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips obsahuje seřazené SVG nápovědné grafiky, ch.rounds[0].webp obsahuje dynamický datový tok WebP

// Při ověřování se spustí atomická spotřeba del(seed), po validaci se seed zneplatní
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Použijte samostatné funkce k odvození oblasti zásahu nebo vygenerování výzvy pro jedno kolo:

```moonbit
// Pouze odvoďte ověřovací body bez vykreslování obrázku
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Samostatně vykreslete interaktivní grafiku a dynamický WebP pro dané kolo
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Popis rozhraní

### Smlouva asynchronního úložiště

- `Store`: charakteristika asynchronního ukládání stavu jednorázové výzvy pomocí korutin, obsahuje `async fn put(Self, Bytes, ttl_s~ : Int32)` (zapisuje seed a dobu vypršení v sekundách) a `async fn del(Self, Bytes) -> Bool` (atomicky smaže a vrátí, zda byl seed platný)
- `MemStore(max_entries?, now_ms?)`: referenční implementace `Store` mapovaná v paměti, podporující maximální počet záznamů a vlastní zpětné volání hodin

### Vstupy pro generování a ověřování

- `Config` / `Config::default()`: konfigurace šířky a výšky plátna, kvality kódování, doby vypršení, počtu kol a tolerance zásahu
- `create_challenge(cfg, salt, seed)`: čistě funkční vstup bez I/O, generuje `Challenge` obsahující všechna kola
- `verify_clicks(cfg, salt, seed, clicks)`: čistě funkční vstup bez I/O, bez dodatečné alokace ověřuje souřadnice kliknutí a stav zásahu kruhových oblastí
- `Captcha(store, salt, config?)`: váže nasazenou hodnotu soli `salt`, volitelnou konfiguraci `Config` a backend úložiště a ověřuje parametry
- `Captcha::create_with_seed(seed)`: asynchronně vygeneruje `Challenge` a prostřednictvím `put(seed, ttl_s~)` ji zapíše do `store`
- `Captcha::verify(seed, clicks)`: spustí atomické spotřební volání `del(seed)` a ověří souřadnice kliknutí
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: podle deterministického algoritmu rozložení vrátí všechny `Target` (středy a poloměry zásahu) a určí, zda daná souřadnice spadá do zásahové oblasti
- `generate_round(cfg, salt, seed, round_idx)`: samostatně vykreslí obrázek a SVG nápovědu pro jedno kolo `Round`

### Konstanty a chyby

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: omezení pro délku soli, délku seedu, výchozí dobu platnosti, výchozí maximální počet ukládaných seedů a maximální počet kol
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`, poskytuje metodu `message()`

## Návrh architektury

- Deterministické kryptografické odvození: pomocí `hash_uint64_block` z [blake3](https://github.com/anydb-run/api/tree/main/blake3) odvozuje seed v skalárních registrech bez alokace a spolu s `WyRand` zajišťuje shodu souřadnic zásahu napřícs backends
- Pozadí rozptýleného světla a dávkové zpracování částic: rozložení částic využívá pole struktur s předem vypočtenými složkami sinusů a kosinů fází. Backend Native zrychluje pomocí rozšíření C/SIMD vykreslování rozptýleného světla a bezvětvené směšování světelných skvrn na ARM64 NEON a x86_64 AVX2; ostatní backends používají skalární nebo SWAR cesty a podle obálkových obdélníků odfiltrují neviditelné oblasti

## Hodnocení výkonu

${ ./bench.md }

Konfiguraci benchmarkového programu a analýzu spotřeby času najdete v [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
